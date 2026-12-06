---
title: Items::ItemPreviewSpec
description: >-
  Describes a temporary display item for getItemPreviewTooltip. The plugin fills
  this structure.
published: true
date: '2026-12-06T23:08:53.409Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:53.409Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/item.h</span></div>

<p>The preview does not change gameplay items, unique-drop flags, or the player's inventory. Unspecified rolls use the game's preview values. These examples do not predict the result of a purchase.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to ItemPreviewSpecSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Set ItemPreviewShowStatRanges to show ranges or zero to show values. Other bits are invalid.</td></tr>
<tr><td><span class="d2rl-name">code</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's four-byte base item code. Use MakeItemCode to encode it.</td></tr>
<tr><td><span class="d2rl-name">quality</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/quality">Quality</a></td><td>The requested game quality. Select Normal through Crafted. Inferior is not supported.</td></tr>
<tr><td><span class="d2rl-name">qualityRecordId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The zero-based SetItems or UniqueItems row for Set or Unique quality. Use UINT32_MAX for other qualities.</td></tr>
<tr><td><span class="d2rl-name">runewordRecordId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The zero-based Runes row for a Normal or Superior item, or UINT32_MAX for no runeword.</td></tr>
<tr><td><span class="d2rl-name">itemLevel</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The native item level to use for the preview, from 1 to 99.</td></tr>
<tr><td><span class="d2rl-name">stateFlags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>A mask of ItemStateIdentified and ItemStateEthereal for the preview item. Zero sets neither state.</td></tr>
<tr><td><span class="d2rl-name">socketCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The requested number of sockets, from zero to six. It must match the rune count if a runeword is specified.</td></tr>
<tr><td><span class="d2rl-name">prefixIds</span></td><td><span class="d2rl-type">uint32_t[3]</span></td><td>One-based MagicPrefix IDs, not combined IDs. Zero omits the prefix. Magic quality can use only the first slot. Rare and Crafted quality can use all three slots. Other qualities must leave all slots zero.</td></tr>
<tr><td><span class="d2rl-name">suffixIds</span></td><td><span class="d2rl-type">uint32_t[3]</span></td><td>One-based MagicSuffix IDs, not combined IDs. Zero omits the suffix. Magic quality can use only the first slot. Rare and Crafted quality can use all three slots. Other qualities must leave all slots zero.</td></tr>
<tr><td><span class="d2rl-name">statCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of entries in stats, at most MaxItemPreviewStats.</td></tr>
<tr><td><span class="d2rl-name">stats</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/item-preview-stat">const ItemPreviewStat*</a></td><td>The stat overrides, or null if statCount is zero. They apply after the game's quality and affix properties.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/item/get-item-preview-tooltip">ItemService.getItemPreviewTooltip</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

