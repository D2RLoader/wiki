---
title: Types of inventory.h
description: >-
  The types of D2RLPlugin/inventory.h: 10 structs, 9 enums, 2 callback types, 1
  handle.
published: true
date: '2026-12-06T23:08:46.656Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:46.656Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/inventory/item-filter">Inventory::ItemFilter</a></td><td>Selects item containers to search. The plugin can supply this filter to forEachInventoryItem or forEachGroundItem.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/inventory/item-policy-request">Inventory::ItemPolicyRequest</a></td><td>Describes a placement to ItemPolicyCallback. D2RLoader supplies the request and its array as copied data.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/inventory/item-type-four-cc">Inventory::ItemTypeFourCC</a></td><td>Holds a D2 item type code as four bytes. D2RLoader copies the code from ItemTypes for item policy callbacks.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/inventory/local-player-page-move-request">Inventory::LocalPlayerPageMoveRequest</a></td><td>Describes one move between the cursor and a custom player page. The plugin fills this structure.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/inventory/page-registration-info">Inventory::PageRegistrationInfo</a></td><td>Holds the details that D2RLoader returns from getRegistrationInfo. The plugin supplies the output buffer.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/inventory/player-page-charm-policy-configuration">Inventory::PlayerPageCharmPolicyConfiguration</a></td><td>Chooses which carried pages activate charm bonuses. The plugin fills this structure while the page is staged during load.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/inventory/player-page-configuration">Inventory::PlayerPageConfiguration</a></td><td>Sets the dimensions of a custom player page. The plugin fills this structure before calling configurePlayerPage.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/inventory/player-page-configuration-info">Inventory::PlayerPageConfigurationInfo</a></td><td>Holds the grid details that D2RLoader returns from getPlayerPageConfigurationInfo. The plugin supplies the buffer.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/inventory/player-page-item-policy">Inventory::PlayerPageItemPolicy</a></td><td>Sets or clears the item admission policy for one registered page. The plugin fills this structure.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/inventory/player-page-registration">Inventory::PlayerPageRegistration</a></td><td>Describes the custom player page to register. The plugin fills this structure before calling registerPlayerPage.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Enums</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/inventory/item-placement-reason">Inventory::ItemPlacementReason</a></td><td>Identifies why D2RLoader checks the item policy for a custom player page.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/inventory/item-policy-decision">Inventory::ItemPolicyDecision</a></td><td>Tells D2RLoader whether an item can enter a custom player page. The plugin returns this value.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/inventory/iteration-action">Inventory::IterationAction</a></td><td>Tells D2RLoader whether to visit more items after an ItemCallback call. The plugin returns this value.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/inventory/local-player-page-move-kind">Inventory::LocalPlayerPageMoveKind</a></td><td>Selects the direction of an item move between the cursor and a custom player page.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/inventory/page-configuration-state">Inventory::PageConfigurationState</a></td><td>Describes the state of the grid for a registered custom player page.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/inventory/page-registration-state">Inventory::PageRegistrationState</a></td><td>Describes the state of a page registration, separate from whether its grid is configured.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/inventory/player-page-charm-policy">Inventory::PlayerPageCharmPolicy</a></td><td>Selects which carried pages can activate charm bonuses. The plugin sets this value in the charm policy.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/inventory/player-page-inactive-charm-tint">Inventory::PlayerPageInactiveCharmTint</a></td><td>Selects one of D2R's native stored item tint colors for charms with inactive bonuses.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/inventory/result">Inventory::Result</a></td><td>Reports the outcome of a call to the inventory service.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Callback types</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/inventory/item-callback">Inventory::ItemCallback</a></td><td>Receives one matching item during forEachInventoryItem or forEachGroundItem.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/inventory/item-policy-callback">Inventory::ItemPolicyCallback</a></td><td>Decides whether a custom player page accepts an item.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Handles</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Inventory::PageRegistrationHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a custom player page registration. D2RLoader returns this handle from registerPlayerPage. The handle belongs to the plugin and load generation that registered the page. Zero (InvalidHandle) identifies no page.</td><td>0.2.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

