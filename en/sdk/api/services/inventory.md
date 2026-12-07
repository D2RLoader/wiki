---
title: InventoryService
description: The 14 functions of InventoryService, declared in D2RLPlugin/inventory.h.
published: true
date: '2026-12-07T00:59:25.863Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:05.730Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/inventory">Types of inventory.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> InventoryService.<a href="/en/sdk/api/services/inventory/configure-player-page">configurePlayerPage</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/inventory">PageRegistrationHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/inventory/player-page-configuration">const PlayerPageConfiguration*</a> configuration ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Sets the dimensions of a custom player page. Each dimension is 1 to 16 cells.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> InventoryService.<a href="/en/sdk/api/services/inventory/configure-player-page-charm-policy">configurePlayerPageCharmPolicy</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/inventory/player-page-charm-policy-configuration">const PlayerPageCharmPolicyConfiguration*</a> configuration ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Chooses which carried pages grant charm bonuses. This does not affect which items can enter the custom page.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> InventoryService.<a href="/en/sdk/api/services/inventory/configure-player-page-item-policy">configurePlayerPageItemPolicy</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/inventory/player-page-item-policy">const PlayerPageItemPolicy*</a> policy ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Sets or clears the callback that decides which items can enter a custom page.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> InventoryService.<a href="/en/sdk/api/services/inventory/execute-local-player-move">executeLocalPlayerMove</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/inventory">PageRegistrationHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/inventory/local-player-page-move-request">const LocalPlayerPageMoveRequest*</a> request ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Moves an item between the cursor and a custom page of the local player on the game host.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> InventoryService.<a href="/en/sdk/api/services/inventory/for-each-ground-item">forEachGroundItem</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a> player, <a class="d2rl-type" href="/en/sdk/api/types/inventory/item-filter">const ItemFilter*</a> filter, <a class="d2rl-type" href="/en/sdk/api/types/inventory/item-callback">ItemCallback</a> callback, <span class="d2rl-type">void*</span> userData ) <span class="d2rl-flag">v0.5.0</span> <span class="d2rl-flag d2rl-new">NEW</span></div>
<p>Lists ground items in the rooms near a player. It searches the same rooms as a stock pickup click.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> InventoryService.<a href="/en/sdk/api/services/inventory/for-each-inventory-item">forEachInventoryItem</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a> player, <a class="d2rl-type" href="/en/sdk/api/types/inventory/item-filter">const ItemFilter*</a> filter, <a class="d2rl-type" href="/en/sdk/api/types/inventory/item-callback">ItemCallback</a> callback, <span class="d2rl-type">void*</span> userData ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Lists items in a player's inventory and available shared stash. The inventory includes the cursor and equipment.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> InventoryService.<a href="/en/sdk/api/services/inventory/get-cursor-item">getCursorItem</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a> player, <a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle*</a> item ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Gets the handle of the item on a player's cursor.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> InventoryService.<a href="/en/sdk/api/services/inventory/get-equipped-item">getEquippedItem</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a> player, <span class="d2rl-type">int32_t</span> bodyLocation, <a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle*</a> item ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Gets the handle of the item equipped at a player's body location.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> InventoryService.<a href="/en/sdk/api/services/inventory/get-local-player">getLocalPlayer</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle*</a> player ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Gets a handle for the local client player. The handle belongs to the plugin and becomes stale in a new session.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> InventoryService.<a href="/en/sdk/api/services/inventory/get-player-page-configuration-info">getPlayerPageConfigurationInfo</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/inventory">PageRegistrationHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/inventory/player-page-configuration-info">PlayerPageConfigurationInfo*</a> info ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Reads a custom page's dimensions, configuration revision, and state.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> InventoryService.<a href="/en/sdk/api/services/inventory/get-registration-info">getRegistrationInfo</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/inventory">PageRegistrationHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/inventory/page-registration-info">PageRegistrationInfo*</a> info ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Reads the state and owner generation of a page registration.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> InventoryService.<a href="/en/sdk/api/services/inventory/is-item-type-code-known">isItemTypeCodeKnown</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/inventory/item-type-four-cc">ItemTypeFourCC</a> itemType, <span class="d2rl-type">bool*</span> known ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Tests whether the active RotW ItemTypes table contains an item type code.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> InventoryService.<a href="/en/sdk/api/services/inventory/register-player-page">registerPlayerPage</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/inventory/player-page-registration">const PlayerPageRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/inventory">PageRegistrationHandle*</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Registers a custom player page and reserves its slot. A page registered during plugin load becomes active on commit.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> InventoryService.<a href="/en/sdk/api/services/inventory/unregister-player-page">unregisterPlayerPage</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/inventory">PageRegistrationHandle</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Removes a page registration and releases its slot. The plugin can call this during unload.</p>
</div>

