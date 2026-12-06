---
title: Items::Quality
description: >-
  Identifies the game's item quality in a snapshot or selects a quality for
  creation or preview.
published: true
date: '2026-12-06T23:08:54.400Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:54.400Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>Native (D2R)</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Unknown</span></td><td>0</td><td>No quality is specified. A creation or preview request cannot use this value.</td></tr>
<tr><td><span class="d2rl-type">Inferior</span></td><td>1</td><td>Low quality, such as Cracked. A preview cannot use this quality.</td></tr>
<tr><td><span class="d2rl-type">Normal</span></td><td>2</td><td>Standard quality, without a low or superior quality modifier.</td></tr>
<tr><td><span class="d2rl-type">Superior</span></td><td>3</td><td>High base quality, distinct from Magic quality.</td></tr>
<tr><td><span class="d2rl-type">Magic</span></td><td>4</td><td>Magic quality, with room for at most one magic prefix and one magic suffix.</td></tr>
<tr><td><span class="d2rl-type">Set</span></td><td>5</td><td>An item from a SetItems row.</td></tr>
<tr><td><span class="d2rl-type">Rare</span></td><td>6</td><td>Rare quality, which can hold more magic affixes than Magic quality.</td></tr>
<tr><td><span class="d2rl-type">Unique</span></td><td>7</td><td>An item from a UniqueItems row.</td></tr>
<tr><td><span class="d2rl-type">Crafted</span></td><td>8</td><td>The quality used for crafted items.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/item/item-create-spec">Items::ItemCreateSpec</a></li>
<li><a href="/en/sdk/api/types/item/item-info">Items::ItemInfo</a></li>
<li><a href="/en/sdk/api/types/item/item-preview-spec">Items::ItemPreviewSpec</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

