---
title: Items::ItemInfo
description: >-
  Holds a copy of an item's identity, location, and basic state. D2RLoader fills
  this snapshot.
published: true
date: '2026-12-06T23:08:53.258Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:53.258Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to ItemInfoSize before getItemInfo. D2RLoader also writes that size.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Snapshot flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">handle</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a></td><td>The item handle that D2RLoader assigned to the calling plugin.</td></tr>
<tr><td><span class="d2rl-name">code</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's four-byte base item code, or zero if the base item row is unavailable.</td></tr>
<tr><td><span class="d2rl-name">classId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's base item class ID, which identifies the item data row.</td></tr>
<tr><td><span class="d2rl-name">runtimeId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's runtime unit ID, distinct from the SDK item handle.</td></tr>
<tr><td><span class="d2rl-name">container</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/item-container">ItemContainer</a></td><td>The location that D2RLoader determined from the item's native mode and inventory page.</td></tr>
<tr><td><span class="d2rl-name">inventoryPage</span></td><td><span class="d2rl-type">int32_t</span></td><td>The game's inventory page number, or -1 if the item has no page.</td></tr>
<tr><td><span class="d2rl-name">sharedStashPage</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The zero-based shared stash tab number, or UINT32_MAX if the tab is unknown or the item is elsewhere.</td></tr>
<tr><td><span class="d2rl-name">bodyLocation</span></td><td><span class="d2rl-type">int32_t</span></td><td>The game's body location ID for the item's equipment slot.</td></tr>
<tr><td><span class="d2rl-name">x</span></td><td><span class="d2rl-type">int32_t</span></td><td>The horizontal position from the game's item location snapshot.</td></tr>
<tr><td><span class="d2rl-name">y</span></td><td><span class="d2rl-type">int32_t</span></td><td>The vertical position from the game's item location snapshot.</td></tr>
<tr><td><span class="d2rl-name">quality</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/quality">Quality</a></td><td>The game's current quality number for the item.</td></tr>
<tr><td><span class="d2rl-name">itemLevel</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's current item level, not the level required to use the item.</td></tr>
<tr><td><span class="d2rl-name">quantity</span></td><td><span class="d2rl-type">int32_t</span></td><td>The stack quantity or amount of gold. A non-stackable item other than gold has a quantity of one.</td></tr>
<tr><td><span class="d2rl-name">durability</span></td><td><span class="d2rl-type">int32_t</span></td><td>The item's current durability from the game's Durability stat.</td></tr>
<tr><td><span class="d2rl-name">maximumDurability</span></td><td><span class="d2rl-type">int32_t</span></td><td>The maximum durability calculated by the game for this item.</td></tr>
<tr><td><span class="d2rl-name">qualityRecordId</span></td><td><span class="d2rl-type">int32_t</span></td><td>The zero-based row in LowQualityItems, SetItems, or UniqueItems for Inferior, Set, or Unique quality, respectively. Do not use this field for other qualities.</td></tr>
<tr><td><span class="d2rl-name">generationSeed</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's item initialization seed.</td></tr>
<tr><td><span class="d2rl-name">itemSeed</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's saved starting seed for the item.</td></tr>
<tr><td><span class="d2rl-name">stateFlags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>A mask of ItemStateIdentified and ItemStateEthereal for the item's current state.</td></tr>
<tr><td><span class="d2rl-name">socketCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The total number of sockets, including empty sockets.</td></tr>
<tr><td><span class="d2rl-name">socketedItemCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of items inserted into the sockets.</td></tr>
<tr><td><span class="d2rl-name">prefixIds</span></td><td><span class="d2rl-type">uint32_t[3]</span></td><td>Three prefix slots in the same combined ID space as ItemCreateSpec. For a completed runeword, prefixIds[0] instead contains the game's name string ID for the runeword.</td></tr>
<tr><td><span class="d2rl-name">suffixIds</span></td><td><span class="d2rl-type">uint32_t[3]</span></td><td>Three suffix slots in the same combined ID space as ItemCreateSpec.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/item/get-item-info">ItemService.getItemInfo</a></li>
<li><a href="/en/sdk/api/types/inventory/item-callback">Inventory::ItemCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

