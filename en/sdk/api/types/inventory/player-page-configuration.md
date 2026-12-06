---
title: Inventory::PlayerPageConfiguration
description: >-
  Sets the dimensions of a custom player page. The plugin fills this structure
  before calling configurePlayerPage.
published: true
date: '2026-12-06T23:08:49.082Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:49.082Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<p>D2S stores each item coordinate in four bits, so each dimension accepts 1 to 16 cells. After the native grid has been used, a different size returns Busy. Restart the game before changing it.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of the grid configuration in bytes. Set it to PlayerPageConfigurationSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Grid configuration flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">width</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of columns in the grid. Set it to 1 through 16 cells.</td></tr>
<tr><td><span class="d2rl-name">height</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of rows in the grid. Set it to 1 through 16 cells.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/inventory/configure-player-page">InventoryService.configurePlayerPage</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/inventory">All types of D2RLPlugin/inventory.h</a></p>

