---
title: Inventory::ItemFilter
description: >-
  Selects item containers to search. The plugin can supply this filter to
  forEachInventoryItem or forEachGroundItem.
published: true
date: '2026-12-06T23:08:47.020Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:47.020Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<p>A null filter includes all containers that the call searches.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of the filter in bytes. Set it to ItemFilterSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Filter flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">containerMask</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The bit mask of containers to include. Use Items::ContainerBit for each selected container. A zero mask matches no containers. Ground items require the Ground bit.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. Set this field to zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/inventory/for-each-ground-item">InventoryService.forEachGroundItem</a></li>
<li><a href="/en/sdk/api/services/inventory/for-each-inventory-item">InventoryService.forEachInventoryItem</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/inventory">All types of D2RLPlugin/inventory.h</a></p>

