---
title: Inventory and Custom Player Pages
description: Find existing items, and add custom player pages with their own policies.
published: true
date: '2026-12-07T00:57:57.977Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:57.977Z'
---

# Inventory and Custom Player Pages

Use `InventoryService` to find existing items or register custom player pages.

Existing items use safe handles owned by the plugin. Get the local player from a UI callback, then inspect the cursor, equipment, belt, inventory, cube, trade, personal stash, custom page, or shared stash. Cursor and equipment lookups return handles. Inventory searches give the callback a copied `Items::ItemInfo` for each match. `ItemService::getItemInfo` can refresh one handle later. Normal item calls never expose a native pointer. Each call checks the plugin, game session, runtime unit id, and item seed again.

`ItemInfo` contains the item code, quality, state, sockets, and affix IDs. If you need item-owned stat rolls or a completed runeword's row, check for the optional `getItemDetails` field. Call it first with a null stat pointer and zero capacity. The returned `statCount` tells you how much space to allocate. Call it again with that space. The item can change between the two calls, so handle `InvalidArgument` if the second call needs more space.

```cpp
if (D2RL::HasItemServiceField(items, D2RL::ItemServiceDetailsFieldEnd)) {
	D2RL::Items::ItemDetails details { .structSize = D2RL::Items::ItemDetailsSize };
	if (items->getItemDetails(context, item, &details, nullptr, 0) == D2RL::Items::Result::Success) {
		std::vector<D2RL::Items::ItemStatValue> stats(details.statCount);
		const auto result = items->getItemDetails(context, item, &details, stats.data(), static_cast<uint32_t>(stats.size()));
		if (result == D2RL::Items::Result::Success) {
			// Use details and stats from this call.
		}
	}
}
```

The stat entries are copies from magic stat lists attached to the item. They are not a final effective stat total. Other sources, such as socketed items, can add values elsewhere. Each entry keeps its stat ID, layer, value, and native list flags. The service includes only lists with flag `0x40` set. Repeated IDs remain separate. For an inferior item, `lowQualityRecordId` selects a LowQualityItems row. For a completed runeword, `runewordRecordId` selects the matching Runes recipe. The service also checks its stored name ID. A value of `-1` means the row could not be resolved.

For an inventory-style hover, use the optional `getItemTooltip` field. Call it on the UI thread with a live item handle from the local player's storage. First pass a null output buffer and zero capacity. `BufferTooSmall` returns the required byte count, including the null byte. Then pass a large enough buffer. The service returns the game's current item text without changing the item. For example, a Trade card can use this text as its hover tooltip.

For a catalog item that does not exist in storage, use `getItemPreviewTooltip`. It builds and destroys a temporary Chronicle display item. It does not change inventory, gameplay items, or unique-drop availability. Call it on the UI thread while a local player is available. It uses the same buffer contract as `getItemTooltip`. Check `ItemServicePreviewTooltipFieldEnd` before use.

`ItemPreviewSpec` selects the base code, quality, affixes, sockets, and item state. Named qualities need the active SetItems or UniqueItems row index. Other qualities use `UINT32_MAX` for that field. Affix IDs are one-based within MagicPrefix or MagicSuffix, not combined runtime IDs. For example, prefix `1` selects the first MagicPrefix record. Zero means no affix.

Optional `ItemPreviewStat` entries replace the total item-owned modifier value for one stat and layer. Values use native units. For example, stat `7` with value `5120` means +20 life. Unlisted values are native examples, not guaranteed purchase rolls. Inferior previews are unsupported. Crafted and superior previews need explicit modifiers because the preview does not choose a crafting recipe or a QualityItems row.

`forEachGroundItem` lists the items that lie on the ground near a player. It searches the same rooms as a stock pickup click. Each `ItemInfo` has the container `Ground`, and `x` and `y` give the ground position. Call it on the game thread for the server items, or on the UI thread for the items that the client sees. The field is optional, so check `InventoryServiceGroundItemsFieldEnd` first. A listed item can still be too far away for a pickup.

```cpp
static auto __cdecl OnGroundItem(const D2RL::PluginContext*, const D2RL::Items::ItemInfo* item, void* userData) noexcept
	-> D2RL::Inventory::IterationAction {
	static_cast<std::vector<D2RL::ItemHandle>*>(userData)->push_back(item->handle);
	return D2RL::Inventory::IterationAction::Continue;
}

std::vector<D2RL::ItemHandle> groundItems;
if (D2RL::HasInventoryServiceField(inventory, D2RL::InventoryServiceGroundItemsFieldEnd)) {
	inventory->forEachGroundItem(context, player, nullptr, OnGroundItem, &groundItems);
}
```

D2RLoader 1.3.1 supports one custom player page without saved plugin ownership. The `logicalId` field already exists in 1.3.1 for registration and network routing. D2RLoader 1.4.0 adds multiple pages and saved plugin ownership in extended saves.

Retail saves allow one custom player page. If another plugin registers a page, registration returns `Conflict` and the loader shows an error notification. Retail saves do not record which plugin owns that page. If a different plugin takes its slot later, it can receive the old page's items. Extended saves allow up to 247 custom player pages. The last page is 252 because D2R stores the page number plus three in one byte for grid links. Each page has its own handle and grid. Its width and height must be from 1 through 16 because D2S item coordinates use four bits. After D2R uses a grid, changing its size returns `Busy`. Restart before testing another size.

Register each page with a different, stable `logicalId`. This example creates two 10-by-4 grids during plugin load. Keep the returned handles until unload.

```cpp
#include <D2RLPlugin/context.h>
#include <D2RLPlugin/inventory.h>
#include <array>

auto RegisterPages(const D2RL::PluginContext* ctx,
	std::array<D2RL::Inventory::PageRegistrationHandle, 2>* pages) noexcept -> bool {
	if (ctx == nullptr || pages == nullptr) return false;
	*pages = {};

	const D2RL::InventoryService* service = nullptr;
	if (ctx->QueryService(&service) != D2RL::ServiceQueryResult::Success) return false;

	if (!D2RL::HasInventoryServiceField(service, D2RL::InventoryServiceConfigurePlayerPageFieldEnd)) return false;

	if (service->registerPlayerPage == nullptr || service->unregisterPlayerPage == nullptr || service->configurePlayerPage == nullptr) return false;

	constexpr std::array ids { "materials", "trophies" };
	for (std::size_t index = 0; index < ids.size(); ++index) {
		D2RL::Inventory::PlayerPageRegistration registration {
			.structSize = D2RL::Inventory::PlayerPageRegistrationSize,
			.logicalId  = ids[index],
		};
		auto result = service->registerPlayerPage(ctx, &registration, &(*pages)[index]);
		if (result == D2RL::Inventory::Result::Success) {
			D2RL::Inventory::PlayerPageConfiguration grid {
				.structSize = D2RL::Inventory::PlayerPageConfigurationSize,
				.width      = 10,
				.height     = 4,
			};
			result = service->configurePlayerPage(ctx, (*pages)[index], &grid);
		}
		if (result == D2RL::Inventory::Result::Success) continue;

		for (auto handle : *pages) {
			if (handle != D2RL::Inventory::InvalidHandle)
				(void)service->unregisterPlayerPage(ctx, handle);
		}
		*pages = {};
		return false;
	}
	return true;
}
```

In retail mode, the second registration returns `Conflict`. In extended mode, both pages can register. Call `configurePlayerPageItemPolicy` for each handle before items can enter either page. Unregister both handles when the plugin unloads.

The loader uses the plugin ID and `logicalId` to identify a page in an extended save. Keep both values stable between plugin releases. Installation scope is not part of this identity. Moving the same plugin between global and mod folders preserves its saved page ownership. Page numbers can change when plugins load in a different order. If an offline character has items from a missing page plugin, the loader first copies the original character save into the `Recovery` folder under `D2RLoader Backups`. The character then loads without those items and shows a warning. If the copy fails, the load stops. Other item placement errors also stop the load.

D2RLoader 1.4.0 uses extended character version `0x44520006` and item version `6`. Earlier extended saves (`0x44520005`, item version `5`) still load. They use the new format after the next save. Older custom-page items do not identify their plugin. If a character has these items, keep only its original custom page active until you load and save it once. The loader stops the load and shows an error if more than one custom page is active. Retail saves keep their format.

`executeLocalPlayerMove` supports `CursorToPage` and `PageToCursor`. A put uses `x` and `y` as the item's top-left cell. A take may use any occupied cell. The loader handles item size, collisions, placement, rollback, and updates. Call it from a game callback on the local game or host. TCP/IP clients use the panel binding path, which sends the request to the host.

The page owner may set an item policy. The callback receives copied item type codes, including the exact type and matching parent types. Use `MakeItemTypeFourCC` and `ItemPolicyRequestMatchesType` to compare them. Only `Allow` accepts a local move. Unknown results reject it. `RemoveOnly` is for saved-item recovery.

Charm activation is separate from item admission. Choose `StockInventoryOnly`, `PlayerPageOnly`, or `StockInventoryAndPlayerPage`. Configure it while the page is staged during plugin load. Only one registered page can select a policy other than `StockInventoryOnly`. After a committed move or save restore, D2RCore reruns the normal inventory update so stats, skills, auras, states, and requirements are refreshed. There is no pre-save veto yet, so use a disposable character while testing a new page provider.

Starting with D2RLoader 1.4.1, a custom page can also require an item in each player's main inventory grid. Pass `PlayerPageCharmPolicyConfigurationSize` as `structSize` and use `D2RL::Items::MakeItemCode` from `<D2RLPlugin/item.h>` to set `requiredInventoryItemCode` to the base item code. For example, `D2RL::Items::MakeItemCode("pou")` names an item with the code `pou`. A value of zero keeps the policy unconditional. Use this field with `PlayerPageOnly` or `StockInventoryAndPlayerPage`.

The cursor, Cube, stash, and other custom pages do not count. When the last matching item leaves the main grid, the custom-page charms stop granting their bonuses. The player can still open the page and move its items. If activating the page would give the player two active charms from the same carry-one group, the custom page stays inactive until the conflict clears. The chosen policy still controls whether charms in the main grid grant bonuses.

