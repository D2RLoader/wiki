---
title: Items::ItemStatValue
description: >-
  Holds one entry that D2RLoader copies from an item-owned magic stat list, not
  the item's final stat total. Several entries can have the same statId and
  layer.
published: true
date: '2026-12-06T23:08:53.827Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:53.827Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">statId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's stat ID from the list entry, as used by ItemStatCost.</td></tr>
<tr><td><span class="d2rl-name">layer</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's layer value for this entry. Its meaning depends on the stat ID.</td></tr>
<tr><td><span class="d2rl-name">value</span></td><td><span class="d2rl-type">int32_t</span></td><td>The raw value in native stat units for this entry alone.</td></tr>
<tr><td><span class="d2rl-name">listFlags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The native flags of the stat list that supplied this entry.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/item/get-item-details">ItemService.getItemDetails</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

