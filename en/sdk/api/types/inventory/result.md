---
title: Inventory::Result
description: Reports the outcome of a call to the inventory service.
published: true
date: '2026-12-06T23:08:49.775Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:49.775Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>D2RLoader completed the call. An enumeration can also end successfully when the callback returns Stop.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>A required input is missing or an argument fails validation.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>2</td><td>The call requested a feature or value that D2RLoader does not support, such as a page dimension above 16 cells.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>3</td><td>D2RLoader could not access required game data, allocate a handle, or complete an internal operation.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>4</td><td>The request conflicts with an existing registration, a page limit, or an item placement constraint.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>5</td><td>D2RLoader could not find the requested page or item.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>6</td><td>The required state is not ready for the operation, or the call requires a different thread.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>7</td><td>D2RLoader could not obtain access for the plugin in its current phase.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>8</td><td>The handle belongs to a different plugin or load generation.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>9</td><td>The player handle no longer resolves, for example because its game session ended.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>10</td><td>D2RLoader caught a fault during the call or received an invalid callback result.</td></tr>
<tr><td><span class="d2rl-type">PolicyRejected</span></td><td>11</td><td>The item policy did not allow the item to enter the page.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/inventory/configure-player-page">InventoryService.configurePlayerPage</a></li>
<li><a href="/en/sdk/api/services/inventory/configure-player-page-charm-policy">InventoryService.configurePlayerPageCharmPolicy</a></li>
<li><a href="/en/sdk/api/services/inventory/configure-player-page-item-policy">InventoryService.configurePlayerPageItemPolicy</a></li>
<li><a href="/en/sdk/api/services/inventory/execute-local-player-move">InventoryService.executeLocalPlayerMove</a></li>
<li><a href="/en/sdk/api/services/inventory/for-each-ground-item">InventoryService.forEachGroundItem</a></li>
<li><a href="/en/sdk/api/services/inventory/for-each-inventory-item">InventoryService.forEachInventoryItem</a></li>
<li><a href="/en/sdk/api/services/inventory/get-cursor-item">InventoryService.getCursorItem</a></li>
<li><a href="/en/sdk/api/services/inventory/get-equipped-item">InventoryService.getEquippedItem</a></li>
<li><a href="/en/sdk/api/services/inventory/get-local-player">InventoryService.getLocalPlayer</a></li>
<li><a href="/en/sdk/api/services/inventory/get-player-page-configuration-info">InventoryService.getPlayerPageConfigurationInfo</a></li>
<li><a href="/en/sdk/api/services/inventory/get-registration-info">InventoryService.getRegistrationInfo</a></li>
<li><a href="/en/sdk/api/services/inventory/is-item-type-code-known">InventoryService.isItemTypeCodeKnown</a></li>
<li><a href="/en/sdk/api/services/inventory/register-player-page">InventoryService.registerPlayerPage</a></li>
<li><a href="/en/sdk/api/services/inventory/unregister-player-page">InventoryService.unregisterPlayerPage</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/inventory">All types of D2RLPlugin/inventory.h</a></p>

