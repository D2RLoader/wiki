---
title: Items::ItemDetails
description: >-
  Holds an item's low quality or runeword details and its stat count. D2RLoader
  fills it for getItemDetails.
published: true
date: '2026-12-06T23:08:52.978Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:52.978Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to ItemDetailsSize before the call. D2RLoader also writes that size.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>A mask that contains ItemDetailRuneword for a completed runeword and is zero otherwise.</td></tr>
<tr><td><span class="d2rl-name">lowQualityRecordId</span></td><td><span class="d2rl-type">int32_t</span></td><td>The zero-based LowQualityItems row for an Inferior item, or -1 if there is no valid row.</td></tr>
<tr><td><span class="d2rl-name">runewordRecordId</span></td><td><span class="d2rl-type">int32_t</span></td><td>The zero-based Runes row, or -1 if the recipe and stored name ID do not identify a matching row.</td></tr>
<tr><td><span class="d2rl-name">runewordNameId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's stored runeword name string ID, or zero if the item is not a completed runeword.</td></tr>
<tr><td><span class="d2rl-name">statCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of item-owned magic stat entries, including repeated IDs. The stats array must have room for this many.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/item/get-item-details">ItemService.getItemDetails</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

