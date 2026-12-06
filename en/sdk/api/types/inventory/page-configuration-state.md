---
title: Inventory::PageConfigurationState
description: Describes the state of the grid for a registered custom player page.
published: true
date: '2026-12-06T23:08:48.369Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:48.369Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Unknown</span></td><td>0</td><td>No grid state is specified.</td></tr>
<tr><td><span class="d2rl-type">Reserved</span></td><td>1</td><td>D2RLoader reserved a slot, but the plugin has not set the grid dimensions.</td></tr>
<tr><td><span class="d2rl-type">Configured</span></td><td>2</td><td>D2RLoader accepted the grid dimensions.</td></tr>
<tr><td><span class="d2rl-type">Closing</span></td><td>3</td><td>D2RLoader has begun to close the page and no longer accepts changes to its dimensions.</td></tr>
<tr><td><span class="d2rl-type">Faulted</span></td><td>4</td><td>A move error made the grid unusable. D2RLoader no longer accepts moves or changes to its dimensions.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/inventory/player-page-configuration-info">Inventory::PlayerPageConfigurationInfo</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/inventory">All types of D2RLPlugin/inventory.h</a></p>

