---
title: Items::GroundPickupResult
description: >-
  Holds the result of a pickup. The plugin supplies the buffer and D2RLoader
  fills it for pickUpGroundItem.
published: true
date: '2026-12-06T23:08:52.266Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:52.266Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.5.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. Set it to GroundPickupResultSize before the call. D2RLoader also writes that size.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Pickup result flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">item</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a></td><td>The surviving item's handle, usually the request handle because the unit ID stays the same. D2RLoader initializes it to InvalidItemHandle. It stays invalid if the item is gone or no handle is available.</td></tr>
<tr><td><span class="d2rl-name">container</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/item-container">ItemContainer</a></td><td>Where the surviving item went: Belt, Inventory, or Cursor. D2RLoader initializes it to Unknown before pickup. It stays Unknown if no item survives, for example when a scroll goes into a tome or the player picks up gold.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved. D2RLoader writes zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/item/pick-up-ground-item">ItemService.pickUpGroundItem</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

