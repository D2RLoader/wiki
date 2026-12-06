---
title: Inventory::PlayerPageConfigurationInfo
description: >-
  Holds the grid details that D2RLoader returns from
  getPlayerPageConfigurationInfo. The plugin supplies the buffer.
published: true
date: '2026-12-06T23:08:49.219Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:49.219Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Set this field to the buffer size in bytes, at least PlayerPageConfigurationInfoRequiredSize. D2RLoader writes the number of bytes it returned.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>PlayerPageConfigurationInfoFlagSaveLoadProtected when the state is Configured, or zero otherwise.</td></tr>
<tr><td><span class="d2rl-name">handle</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/inventory">PageRegistrationHandle</a></td><td>The handle of the page whose grid this structure describes.</td></tr>
<tr><td><span class="d2rl-name">configurationRevision</span></td><td><span class="d2rl-type">uint64_t</span></td><td>Zero before the first configuration. D2RLoader sets it to one on the first configuration and increases it by one for each accepted size change.</td></tr>
<tr><td><span class="d2rl-name">width</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The last configured number of columns, or zero if the plugin has not set the dimensions.</td></tr>
<tr><td><span class="d2rl-name">height</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The last configured number of rows, or zero before the first configuration.</td></tr>
<tr><td><span class="d2rl-name">state</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/inventory/page-configuration-state">PageConfigurationState</a></td><td>The current state of the grid, which can change without a change in dimensions.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. D2RLoader writes zero if the buffer includes this field.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/inventory/get-player-page-configuration-info">InventoryService.getPlayerPageConfigurationInfo</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/inventory">All types of D2RLPlugin/inventory.h</a></p>

