---
title: Items::ItemDestination
description: >-
  Describes where to place an item. The plugin fills it for item creation or a
  move.
published: true
date: '2026-12-06T23:08:52.826Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:52.826Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to ItemDestinationSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Destination flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">container</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/item-container">ItemContainer</a></td><td>The item location to use. Supported destinations depend on the operation.</td></tr>
<tr><td><span class="d2rl-name">placement</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/placement">Placement</a></td><td>Finds the first free grid cell that fits or uses x and y. Automatic ground creation uses the player's position.</td></tr>
<tr><td><span class="d2rl-name">customPageHandle</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The page registration handle for a CustomPage destination. Set it to zero for other containers.</td></tr>
<tr><td><span class="d2rl-name">x</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The horizontal coordinate of the top-left grid cell or ground position for Exact placement.</td></tr>
<tr><td><span class="d2rl-name">y</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The vertical coordinate of the top-left grid cell or ground position for Exact placement.</td></tr>
<tr><td><span class="d2rl-name">sharedStashPage</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The zero-based normal tab number for SharedStash. The destination and request sizes must include this field. <span class="d2rl-since">Since SDK 0.3.0</span></td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved. Set this field to zero. <span class="d2rl-since">Since SDK 0.3.0</span></td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/item/existing-item-move">Items::ExistingItemMove</a></li>
<li><a href="/en/sdk/api/types/item/item-create-spec">Items::ItemCreateSpec</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

