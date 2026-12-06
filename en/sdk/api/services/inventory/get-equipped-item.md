---
title: InventoryService.getEquippedItem
description: Gets the handle of the item equipped at a player's body location.
published: true
date: '2026-12-06T23:08:06.907Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:06.907Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> getEquippedItem( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a> player, <span class="d2rl-type">int32_t</span> bodyLocation, <a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle*</a> item )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>UI or game thread</span><span>After load</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<p>The game thread reads server units. The UI thread reads client units.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a> player<br>The player handle owned by this plugin.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">int32_t</span> bodyLocation<br>The native body location ID, from 0 to 255.</div></div>
<div><span class="d2rl-n">4</span><div><a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle*</a> item<br>Non-null output for the item handle. The loader first writes InvalidItemHandle.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>item has the equipped item handle.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No item is equipped at that body location.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or item is null, player is InvalidPlayerHandle, or bodyLocation is outside 0 to 255.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>The player handle is unknown, its session ended, or the player could not be resolved.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The player handle belongs to a different plugin or load generation.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call came from neither the UI thread nor the game thread.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The loader could not acquire access to an active plugin.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The inventory is missing or invalid, or the loader could not read or create a handle.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>The loader caught a fault, for example while writing item.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/inventory">All functions of InventoryService</a></p>

