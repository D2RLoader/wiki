---
title: Items::ItemCreateSpec
description: >-
  Describes an item to create and where to place it. The plugin fills this
  structure.
published: true
date: '2026-12-06T23:08:52.684Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:52.684Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<p>Affix slots use one-based IDs in the game's combined MagicSuffix, MagicPrefix, and AutoMagic table. For example, with 10 suffix rows, MagicPrefix table-local ID 1 has combined ID 11. The game's once-per-game rule for each Unique row applies unless the plugin sets AllowDuplicateUnique.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to ItemCreateSpecSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>A mask of ItemCreateFlag bits. Zero keeps the default creation rules.</td></tr>
<tr><td><span class="d2rl-name">code</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's four-byte base item code. Use MakeItemCode to encode it.</td></tr>
<tr><td><span class="d2rl-name">quality</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/quality">Quality</a></td><td>The requested game quality. Select Inferior through Crafted.</td></tr>
<tr><td><span class="d2rl-name">qualityRecordId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The zero-based SetItems or UniqueItems row for forced creation. Use RandomQualityRecord to leave the row to the game.</td></tr>
<tr><td><span class="d2rl-name">itemLevel</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The requested native item level, from 1 to INT32_MAX. The game must be able to create the item at that level.</td></tr>
<tr><td><span class="d2rl-name">prefixIds</span></td><td><span class="d2rl-type">uint32_t[3]</span></td><td>Up to three forced prefixes. Each nonzero combined ID must refer to MagicPrefix. Zero leaves that slot unforced.</td></tr>
<tr><td><span class="d2rl-name">suffixIds</span></td><td><span class="d2rl-type">uint32_t[3]</span></td><td>Up to three forced suffixes. Each nonzero combined ID must refer to MagicSuffix. Zero leaves that slot unforced.</td></tr>
<tr><td><span class="d2rl-name">seedMode</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/seed-mode">SeedMode</a></td><td>Selects game-generated seeds or the supplied seed pair.</td></tr>
<tr><td><span class="d2rl-name">generationSeed</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The native initialization seed to use in Deterministic mode. Set it to zero in Random mode.</td></tr>
<tr><td><span class="d2rl-name">itemSeed</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The native saved item seed to use in Deterministic mode. Set it to zero in Random mode.</td></tr>
<tr><td><span class="d2rl-name">quantity</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The requested positive stack quantity or gold amount, at most INT32_MAX and within the applicable stack limit. Use DefaultValue to keep the game's default quantity.</td></tr>
<tr><td><span class="d2rl-name">durability</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The requested current durability, at most the item's maximum. Use DefaultValue to keep the game's default durability.</td></tr>
<tr><td><span class="d2rl-name">socketCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The exact number of empty sockets requested, from zero to six and subject to the item's limit.</td></tr>
<tr><td><span class="d2rl-name">stateFlags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>A mask of ItemStateIdentified and ItemStateEthereal. Zero requests neither state.</td></tr>
<tr><td><span class="d2rl-name">propertyCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of entries in properties, at most MaxProperties.</td></tr>
<tr><td><span class="d2rl-name">properties</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/property-spec">const PropertySpec*</a></td><td>The array of properties to apply. It may be null if propertyCount is zero.</td></tr>
<tr><td><span class="d2rl-name">destination</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/item-destination">ItemDestination</a></td><td>Where to place the new item, for example in an inventory grid, on the cursor, or on the ground.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/item/create-item">ItemService.createItem</a></li>
<li><a href="/en/sdk/api/types/item/transaction">Items::Transaction</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

