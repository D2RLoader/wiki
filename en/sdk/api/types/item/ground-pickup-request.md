---
title: Items::GroundPickupRequest
description: >-
  Describes a ground item that the plugin wants the player to pick up as with a
  click. The line to the item must be clear.
published: true
date: '2026-12-06T23:08:52.125Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:52.125Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.5.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to GroundPickupRequestSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Pickup flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">player</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a></td><td>The handle of the player who picks up the item.</td></tr>
<tr><td><span class="d2rl-name">item</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a></td><td>The handle of the ground item. Use InventoryService::forEachGroundItem to find it.</td></tr>
<tr><td><span class="d2rl-name">placement</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/ground-pickup-placement">GroundPickupPlacement</a></td><td>Selects normal click placement or placement on the cursor.</td></tr>
<tr><td><span class="d2rl-name">maxDistance</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The reach in subtiles. Zero uses the game's normal reach of 4. The maximum is 50.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/item/pick-up-ground-item">ItemService.pickUpGroundItem</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

