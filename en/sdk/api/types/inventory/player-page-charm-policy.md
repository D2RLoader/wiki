---
title: Inventory::PlayerPageCharmPolicy
description: >-
  Selects which carried pages can activate charm bonuses. The plugin sets this
  value in the charm policy.
published: true
date: '2026-12-06T23:08:48.797Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:48.797Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Unknown</span></td><td>0</td><td>No policy is selected. configurePlayerPageCharmPolicy rejects this value.</td></tr>
<tr><td><span class="d2rl-type">StockInventoryOnly</span></td><td>1</td><td>Only the main inventory can activate charm bonuses. This is the default policy.</td></tr>
<tr><td><span class="d2rl-type">PlayerPageOnly</span></td><td>2</td><td>Only the registered custom page can activate charm bonuses.</td></tr>
<tr><td><span class="d2rl-type">StockInventoryAndPlayerPage</span></td><td>3</td><td>Both the main inventory and the registered custom page can activate charm bonuses.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/inventory/player-page-charm-policy-configuration">Inventory::PlayerPageCharmPolicyConfiguration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/inventory">All types of D2RLPlugin/inventory.h</a></p>

