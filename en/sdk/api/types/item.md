---
title: Types of item.h
description: 'The types of D2RLPlugin/item.h: 24 structs, 14 enums, 1 callback type.'
published: true
date: '2026-12-06T23:08:49.966Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:49.966Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/item/affix-augment-request">Items::AffixAugmentRequest</a></td><td>Describes the plugin's request to add one eligible prefix or suffix to an existing Magic or Rare item.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/affix-augment-result">Items::AffixAugmentResult</a></td><td>Holds the outcome that D2RLoader writes to the plugin's buffer for augmentItemAffix.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/existing-item-debit">Items::ExistingItemDebit</a></td><td>Describes a partial debit that the plugin requests in an existing item transaction.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/existing-item-edit">Items::ExistingItemEdit</a></td><td>Describes reversible changes that the plugin requests in an existing item transaction. Use Debit to change quantity.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/existing-item-move">Items::ExistingItemMove</a></td><td>Describes a move that the plugin requests in an existing item transaction.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/existing-item-operation">Items::ExistingItemOperation</a></td><td>Describes one operation that the plugin requests on an existing item. It keeps the item's handle and native identity.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/existing-item-transaction">Items::ExistingItemTransaction</a></td><td>Describes a batch of changes to existing items. The plugin fills it for executeExistingItemTransaction.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/existing-item-transaction-result">Items::ExistingItemTransactionResult</a></td><td>Holds the batch outcome. The plugin supplies the buffer and D2RLoader fills it for executeExistingItemTransaction.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/ground-pickup-request">Items::GroundPickupRequest</a> <span class="d2rl-new">NEW</span></td><td>Describes a ground item that the plugin wants the player to pick up as with a click. The line to the item must be clear.</td><td>0.5.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/ground-pickup-result">Items::GroundPickupResult</a> <span class="d2rl-new">NEW</span></td><td>Holds the result of a pickup. The plugin supplies the buffer and D2RLoader fills it for pickUpGroundItem.</td><td>0.5.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/item-create-spec">Items::ItemCreateSpec</a></td><td>Describes an item to create and where to place it. The plugin fills this structure.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/item-destination">Items::ItemDestination</a></td><td>Describes where to place an item. The plugin fills it for item creation or a move.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/item-details">Items::ItemDetails</a></td><td>Holds an item's low quality or runeword details and its stat count. D2RLoader fills it for getItemDetails.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/item-edit">Items::ItemEdit</a></td><td>Describes an edit that the plugin requests on an existing item. The item keeps its handle and native unit.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/item-info">Items::ItemInfo</a></td><td>Holds a copy of an item's identity, location, and basic state. D2RLoader fills this snapshot.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/item-preview-spec">Items::ItemPreviewSpec</a></td><td>Describes a temporary display item for getItemPreviewTooltip. The plugin fills this structure.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/item-preview-stat">Items::ItemPreviewStat</a></td><td>Describes one exact stat total that the plugin requests across the preview item's magic stat lists.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/item-stat-value">Items::ItemStatValue</a></td><td>Holds one entry that D2RLoader copies from an item-owned magic stat list, not the item's final stat total. Several entries can have the same statId and layer.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/property-spec">Items::PropertySpec</a></td><td>Describes one property that the plugin asks the game to apply during item creation.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/split-stack-request">Items::SplitStackRequest</a></td><td>Describes the plugin's request to split a stored stack onto an empty cursor. The source keeps its saved identity.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/split-stack-result">Items::SplitStackResult</a></td><td>Holds the new stack and remaining quantity. The plugin supplies the buffer and D2RLoader fills it for splitStack.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/transaction">Items::Transaction</a></td><td>Describes an exchange of existing items for new items. The plugin fills it for executeTransaction.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/transaction-input">Items::TransactionInput</a></td><td>Describes one item that the plugin wants to consume in an exchange.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/transaction-result">Items::TransactionResult</a></td><td>Holds the output count of an exchange. The plugin supplies the buffer and D2RLoader fills it for executeTransaction.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Enums</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/item/affix-augment-failure">Items::AffixAugmentFailure</a></td><td>Gives a more specific reason for a failure from augmentItemAffix when D2RLoader can report one.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/affix-kind">Items::AffixKind</a></td><td>Identifies whether an affix is a prefix or suffix, or allows either when choosing a random affix.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/affix-selection">Items::AffixSelection</a></td><td>Selects whether the plugin requests a random affix or specifies its ID.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/edit-field">Items::EditField</a></td><td>Defines the bits that select which fields a plugin requests to change in an item edit.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/existing-item-operation-kind">Items::ExistingItemOperationKind</a></td><td>Selects the payload that the plugin supplies in an ExistingItemOperation.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/ground-pickup-placement">Items::GroundPickupPlacement</a> <span class="d2rl-new">NEW</span></td><td>Selects where pickUpGroundItem puts the item. Both choices require an empty cursor.</td><td>0.5.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/item-container">Items::ItemContainer</a></td><td>Identifies an item's location as classified by D2RLoader or selects a destination for an item.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/item-create-flag">Items::ItemCreateFlag</a></td><td>Defines the optional bits that the plugin can set in ItemCreateSpec::flags.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/item-service-capability">Items::ItemServiceCapability</a></td><td>Identifies optional operations that D2RLoader advertises in ItemService::capabilities.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/placement">Items::Placement</a></td><td>Selects how D2RLoader chooses a position in an ItemDestination.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/quality">Items::Quality</a> <span class="d2rl-native" title="Native (D2R)">D2R</span></td><td>Identifies the game's item quality in a snapshot or selects a quality for creation or preview.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/result">Items::Result</a></td><td>Reports the outcome of an item service call. Each function lists the results it can return.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/seed-mode">Items::SeedMode</a></td><td>Selects where D2RLoader obtains the seeds for item creation.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item/socketed-item-policy">Items::SocketedItemPolicy</a></td><td>Selects what to do with items inserted into the sockets of an item that will be destroyed.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Callback types</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/item/native-item-edit-callback">Items::NativeItemEditCallback</a></td><td>Gives the plugin temporary access to the game's server item unit during editNativeItem.</td><td>0.2.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

