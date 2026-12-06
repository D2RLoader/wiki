---
title: Inventory::PlayerPageCharmPolicyConfiguration
description: >-
  Chooses which carried pages activate charm bonuses. The plugin fills this
  structure while the page is staged during load.
published: true
date: '2026-12-06T23:08:48.933Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:48.933Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<p>This policy is separate from item admission. A required item does not change the policy for stock charms, access to the page, or which items it stores.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to PlayerPageCharmPolicyConfigurationSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The low three bits select a PlayerPageInactiveCharmTint. Zero selects Default. Leave every other bit zero.</td></tr>
<tr><td><span class="d2rl-name">page</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/inventory">PageRegistrationHandle</a></td><td>The handle of the calling plugin's staged page.</td></tr>
<tr><td><span class="d2rl-name">policy</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/inventory/player-page-charm-policy">PlayerPageCharmPolicy</a></td><td>The pages that can activate charm bonuses. Unknown is invalid. Without configuration, only the main inventory can activate the bonuses.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. Set this field to zero. <span class="d2rl-since">Since SDK 0.5.0</span> <span class="d2rl-new">NEW</span></td></tr>
<tr><td><span class="d2rl-name">requiredInventoryItemCode</span></td><td><span class="d2rl-type">uint32_t</span></td><td>An optional base item code from Items::MakeItemCode. D2RLoader 1.4.1 added this field. Zero or an omitted field means no item is required. A nonzero code requires a policy that enables charms on the page. The player must have a matching item in the main inventory grid. If activation would cause a carry-one conflict, the custom page's charms stay inactive until the conflict clears. <span class="d2rl-since">Since SDK 0.5.0</span> <span class="d2rl-new">NEW</span></td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/inventory/configure-player-page-charm-policy">InventoryService.configurePlayerPageCharmPolicy</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/inventory">All types of D2RLPlugin/inventory.h</a></p>

