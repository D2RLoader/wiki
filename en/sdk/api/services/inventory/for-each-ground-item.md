---
title: InventoryService.forEachGroundItem
description: >-
  Lists ground items in the rooms near a player. It searches the same rooms as a
  stock pickup click.
published: true
date: '2026-12-07T00:59:27.862Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:06.486Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> forEachGroundItem( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a> player, <a class="d2rl-type" href="/en/sdk/api/types/inventory/item-filter">const ItemFilter*</a> filter, <a class="d2rl-type" href="/en/sdk/api/types/inventory/item-callback">ItemCallback</a> callback, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>UI or game thread</span><span>After load</span><span>API v0.5.0</span><span>D2RLPlugin/inventory.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasInventoryServiceField(service, InventoryServiceGroundItemsFieldEnd)</code> is true.</p>

<p>The game thread reads server units. The UI thread reads client units. The callback runs on the calling thread. Each ItemInfo has container Ground and its x and y give the ground position. A listed item can be too far for pickUpGroundItem.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a> player<br>The player handle owned by this plugin.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/item-filter">const ItemFilter*</a> filter<br>Null to include Ground. Otherwise set structSize to ItemFilterSize and flags and reserved to zero. A containerMask without Ground lists nothing.</div></div>
<div><span class="d2rl-n">4</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/item-callback">ItemCallback</a> callback<br>Non-null callback. It receives a copied ItemInfo valid until it returns. Return Continue or Stop.</div></div>
<div><span class="d2rl-n">5</span><div><span class="d2rl-type">void*</span> userData<br>A value passed to callback unchanged. It can be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The search finished, including when there were no matches or the callback returned Stop.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The filter's flags or reserved field is not zero.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or callback is null, player is InvalidPlayerHandle, the filter is too small, or an item is invalid when the loader builds its copy.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>The player handle is unknown, its session ended, or the player could not be resolved.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The player handle belongs to a different plugin or load generation.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call came from neither the UI thread nor the game thread.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The loader could not acquire access to an active plugin.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The player has no room, or the loader could not read or create a handle or finish the search.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>The loader caught a fault during the call, or the callback returned an invalid action.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/inventory">All functions of InventoryService</a></p>

