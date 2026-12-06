---
title: Items::GroundPickupPlacement
description: >-
  Selects where pickUpGroundItem puts the item. Both choices require an empty
  cursor.
published: true
date: '2026-12-06T23:08:51.990Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:51.990Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.5.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Automatic</span></td><td>0</td><td>Uses the game's normal click placement. A scroll tries a matching tome, then the belt, then the first free inventory cell.</td></tr>
<tr><td><span class="d2rl-type">Cursor</span></td><td>1</td><td>Puts the item on the player's empty cursor.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/item/ground-pickup-request">Items::GroundPickupRequest</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

