---
title: InventoryService
description: The 14 functions of InventoryService, declared in D2RLPlugin/inventory.h.
published: true
date: '2026-12-06T23:08:05.730Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:05.730Z'
---

<table class="d2rl-functions"><thead><tr><th>Function</th><th>What it does</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/inventory/configure-player-page">configurePlayerPage</a></td><td>Sets the dimensions of a custom player page. Each dimension is 1 to 16 cells.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/inventory/configure-player-page-charm-policy">configurePlayerPageCharmPolicy</a></td><td>Chooses which carried pages grant charm bonuses. This does not affect which items can enter the custom page.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/inventory/configure-player-page-item-policy">configurePlayerPageItemPolicy</a></td><td>Sets or clears the callback that decides which items can enter a custom page.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/inventory/execute-local-player-move">executeLocalPlayerMove</a></td><td>Moves an item between the cursor and a custom page of the local player on the game host.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/inventory/for-each-ground-item">forEachGroundItem</a> <span class="d2rl-new">NEW</span></td><td>Lists ground items in the rooms near a player. It searches the same rooms as a stock pickup click.</td><td>0.5.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/inventory/for-each-inventory-item">forEachInventoryItem</a></td><td>Lists items in a player's inventory and available shared stash. The inventory includes the cursor and equipment.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/inventory/get-cursor-item">getCursorItem</a></td><td>Gets the handle of the item on a player's cursor.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/inventory/get-equipped-item">getEquippedItem</a></td><td>Gets the handle of the item equipped at a player's body location.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/inventory/get-local-player">getLocalPlayer</a></td><td>Gets a handle for the local client player. The handle belongs to the plugin and becomes stale in a new session.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/inventory/get-player-page-configuration-info">getPlayerPageConfigurationInfo</a></td><td>Reads a custom page's dimensions, configuration revision, and state.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/inventory/get-registration-info">getRegistrationInfo</a></td><td>Reads the state and owner generation of a page registration.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/inventory/is-item-type-code-known">isItemTypeCodeKnown</a></td><td>Tests whether the active RotW ItemTypes table contains an item type code.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/inventory/register-player-page">registerPlayerPage</a></td><td>Registers a custom player page and reserves its slot. A page registered during plugin load becomes active on commit.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/inventory/unregister-player-page">unregisterPlayerPage</a></td><td>Removes a page registration and releases its slot. The plugin can call this during unload.</td><td>0.2.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/inventory">The types of D2RLPlugin/inventory.h</a></p>

