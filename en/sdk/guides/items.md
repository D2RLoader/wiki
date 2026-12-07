---
title: Item Creation and Transactions
description: Inspect, create, edit, and delete items, and make all-or-nothing exchanges.
published: true
date: '2026-12-07T00:57:58.086Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:58.086Z'
---

# Item Creation and Transactions

Use `ItemService` to work with items without a native hook. Queue changes with `ThreadService::runOnGameThread`. Only a local game or TCP/IP host may change game items. A TCP/IP client sends a plugin message to the host. The host uses `getPeerPlayer` to find that client, then changes items through the returned player handle.

`createItem` starts with an item code and quality. It can also set the item level, a SetItems or UniqueItems row, up to three prefix and suffix ids, quantity, durability, sockets, identified or ethereal state, fixed seeds, and extra properties. It can place the item automatically or at an exact position in the inventory, cube, personal stash, shared stash, custom page, cursor, or ground. An unsupported destination returns `Unsupported` before the item appears. Outputs created by `executeTransaction` use the same destinations.

Shared-stash writes are an optional feature. Check the capability before using them:

```cpp
const bool canWriteSharedStash = D2RL::HasItemServiceCapability(
	items,
	D2RL::Items::ItemServiceCapability::SharedStashWrite);
```

Set `sharedStashPage` to the normal tab number, starting at zero. For example, zero means the first normal shared-stash tab. The loader rejects remove-only tabs and tabs that are not active. Keep both `ItemCreateSpec::structSize` and `ItemDestination::structSize` set to their current `Size` constants when the destination is a shared-stash tab.

Properties use the same format as cube recipes. `propertyId` is the numeric `*Id` from `Properties.txt`, not an `ItemStatCost.txt` stat id. `parameter` uses the meaning defined by that property row and is zero for many normal properties. `minimum` and `maximum` set the roll range. Use `MakeExactProperty(propertyId, value, parameter)` for one exact value. One property may update several D2R stats. The `item-transaction` sample uses Properties `*Id 0` for exactly `+25 Defense`.

`generationSeed` controls item generation. `itemSeed` is stored on the item. Both must be zero in `Random` mode. `Deterministic` mode supplies both and checks that D2R kept them. Prefix and suffix ids use D2R's one-based combined MagicAffix ids, in MagicSuffix, MagicPrefix, then AutoMagic order. They are not row numbers from one source file. For example, when MagicSuffix has 10 rows, MagicPrefix table-local ID 1 has combined ID 11. Set and Unique rows are zero-based. `RandomQualityRecord` lets D2R choose. D2R's once-per-game rule for each Unique row stays enabled by default, including for random selection. Set `ItemCreateFlag::AllowDuplicateUnique` only when the plugin intentionally permits the same Unique row more than once. Set items do not use that rule. `ItemCreateFlag::StartItem` marks the item as a character start item, like the charstats.txt items of a new character.

`editItem` changes supported fields on the existing item. Its handle, runtime id, socket contents, and other data stay the same. V1 can change quantity, durability, identified state, item level, socket count, and turn ethereal on. It cannot safely turn ethereal off. Stored and cursor items can be edited. Other locations are rejected before any change.

`destroyItem` removes a whole item. `executeTransaction` handles exchanges. It can consume whole items or part of a stack, create any number of outputs, and apply everything as one operation. If validation, creation, placement, or space checks fail, it removes new outputs and restores the inputs. Use `RejectIfNotEmpty` to protect socketed inputs. Choose `DestroyContents` only when the socket contents should be deleted too. A non-stackable item has a quantity of one.

`executeExistingItemTransaction` changes items that must keep their handles and native identity. Pass a tagged array of `Debit`, `Edit`, and `Move` operations. A debit must leave a positive quantity; use `executeTransaction` when an input should be consumed completely. Debits and edits accept stored or cursor items. Atomic edits cover durability, identified state, and item level. Atomic moves cover the normal inventory, Cube, personal stash, normal shared-stash tabs, and the current custom page. Equipment, cursor, belt, trade, corpse, and ground moves are not accepted. A batch may contain up to 4,096 operations.

Every operation is validated before mutation. Moved items are removed from a temporary occupancy model first, so a single transaction can swap or chain their locations, including moves between shared-stash tabs. If a native placement or postcondition fails, D2RLoader restores every source and destination. The handles, runtime ids, seeds, sockets, and unrelated item data stay intact. `failureIndex` identifies the rejected operation.

```cpp
if (!D2RL::HasItemServiceCapability(
		items,
		D2RL::Items::ItemServiceCapability::SharedStashWrite)) {
	return;
}

D2RL::Items::ExistingItemOperation operations[2] {};
auto& toShared = operations[0];
toShared.structSize = D2RL::Items::ExistingItemOperationSize;
toShared.kind = D2RL::Items::ExistingItemOperationKind::Move;
toShared.item = inventoryItem;
toShared.move.destination.structSize = D2RL::Items::ItemDestinationSize;
toShared.move.destination.container = D2RL::Items::ItemContainer::SharedStash;
toShared.move.destination.placement = D2RL::Items::Placement::Automatic;
toShared.move.destination.sharedStashPage = 0; // First normal tab.

auto& fromShared = operations[1];
fromShared.structSize = D2RL::Items::ExistingItemOperationSize;
fromShared.kind = D2RL::Items::ExistingItemOperationKind::Move;
fromShared.item = sharedStashItem;
fromShared.move.destination.structSize = D2RL::Items::ItemDestinationSize;
fromShared.move.destination.container = D2RL::Items::ItemContainer::PersonalStash;
fromShared.move.destination.placement = D2RL::Items::Placement::Automatic;

const D2RL::Items::ExistingItemTransaction transaction {
	.structSize     = D2RL::Items::ExistingItemTransactionSize,
	.player         = player,
	.operationCount = 2,
	.operations     = operations,
};
D2RL::Items::ExistingItemTransactionResult result {
	.structSize = D2RL::Items::ExistingItemTransactionResultSize,
};
items->executeExistingItemTransaction(context, &transaction, &result);
```

`splitStack` moves part of one stored stack to the empty cursor as one atomic operation. The source keeps the same handle and saved identity. The new cursor stack receives its own saved identity. The requested quantity must be at least one and must leave at least one item in the source stack. Equipment, belt, cursor, ground, and detached items are rejected.

This function was appended to the V1 service table. Check its field size before calling it so the plugin can still load with an older D2RLoader build.

```cpp
if (D2RL::HasItemServiceField(items, D2RL::ItemServiceSplitStackFieldEnd)) {
	const D2RL::Items::SplitStackRequest request {
		.structSize = D2RL::Items::SplitStackRequestSize,
		.player     = player,
		.sourceItem = stack,
		.quantity   = 5,
	};
	D2RL::Items::SplitStackResult result {
		.structSize = D2RL::Items::SplitStackResultSize,
	};
	const auto split = items->splitStack(context, &request, &result);
}
```

`pickUpGroundItem` picks up one ground item for a player, as a click on the item does. The game moves the item and sends the same item packets as for a click. Call it on the game thread of a local game or a TCP/IP host. A remote client gets `NotAuthoritative`, and other threads get `Busy`.

- `placement` `Automatic` uses the stock rules: a scroll goes into a matching tome, a potion into the belt, and other items into the first free inventory cell. `Cursor` puts the item on the cursor.
- `maxDistance` is the reach in subtiles. Zero uses the stock reach of 4. The maximum is 50. The line to the item must also be free.
- `NotFound`: the item is not on the ground near the player, or it is out of reach or behind a wall. `Conflict`: the player holds a cursor item, or the item has no room. In both cases the item stays where it is.

The item keeps its unit id, so the result usually gives the same handle back, with its new container. Check `ItemServiceGroundPickupFieldEnd` first.

```cpp
if (D2RL::HasItemServiceField(items, D2RL::ItemServiceGroundPickupFieldEnd)) {
	const D2RL::Items::GroundPickupRequest request {
		.structSize = D2RL::Items::GroundPickupRequestSize,
		.player     = player,
		.item       = groundItem,
		.placement  = D2RL::Items::GroundPickupPlacement::Automatic,
	};
	D2RL::Items::GroundPickupResult result {
		.structSize = D2RL::Items::GroundPickupResultSize,
	};
	if (items->pickUpGroundItem(context, &request, &result) == D2RL::Items::Result::Success) {
		// result.container is Belt, Inventory, or Cursor.
	}
}
```

`augmentItemAffix` adds one eligible prefix or suffix to an existing Magic or Rare item. The item keeps its handle, saved identity, and random seeds. The target and an optional payment item must be in an inventory, Cube, personal stash, current custom page, or on the cursor. Shared-stash items are not supported. The payment can be part of a stack or the whole item.

This function is also optional. Check its field and capability before calling it:

```cpp
const bool canAddAffix = D2RL::HasItemServiceField(
	items,
	D2RL::ItemServiceAffixAugmentFieldEnd)
	&& D2RL::HasItemServiceCapability(
		items,
		D2RL::Items::ItemServiceCapability::AffixAugment);
if (!canAddAffix) {
	return;
}

const D2RL::Items::AffixAugmentRequest request {
	.structSize      = D2RL::Items::AffixAugmentRequestSize,
	.player          = player,
	.item            = targetItem,
	.paymentItem     = currencyItem,
	.paymentQuantity = 1,
	.selection       = D2RL::Items::AffixSelection::RandomEligible,
	.kind            = D2RL::Items::AffixKind::Either,
};
D2RL::Items::AffixAugmentResult result {
	.structSize = D2RL::Items::AffixAugmentResultSize,
};
const auto status = items->augmentItemAffix(context, &request, &result);
if (status == D2RL::Items::Result::Success) {
	// result.appliedKind, result.appliedAffixId, and result.appliedSlot describe it.
}
```

`RandomEligible` requires `affixId` to be zero. It can choose either side, or you can request only a prefix or suffix. `ExplicitId` requires that exact side and a nonzero combined affix ID. Combined IDs use the same numbering as `ItemInfo`: MagicSuffix rows first, then MagicPrefix rows. For a completed runeword, `ItemInfo::prefixIds[0]` instead contains its name string ID. Do not use that value as an affix ID.

Set `maxPrefixes`, `maxSuffixes`, and `maxAffixes` to zero to use D2R's normal limits. A plugin can set smaller values for its own crafting rule. Magic items allow one prefix and one suffix. Rare items allow three of each, with six in total. Rare jewels keep their native total limit of four.

For a free operation, leave `paymentItem` invalid and `paymentQuantity` zero. On an ordinary failure, the target and payment stay unchanged. Check `result.failure` for the specific reason. `RollbackFailed` means a native error made the final state uncertain. Do not retry affix changes in that game session; D2RLoader blocks them until the next session as a safety measure.

`editNativeItem` is for changes V1 cannot describe. It requires `PluginFlags::NativeHooks` and gives a native pointer to a game callback. The pointer expires when the callback returns. D2RLoader does not check or publish raw changes. Normal item inspection, creation, editing, deletion, and exchanges do not need `NativeHooks`.

