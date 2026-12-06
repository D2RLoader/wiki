---
title: Inventory::ItemCallback
description: Receives one matching item during forEachInventoryItem or forEachGroundItem.
published: true
date: '2026-12-06T23:08:46.825Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:46.825Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/inventory/iteration-action">IterationAction</a> Inventory::ItemCallback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/item/item-info">const Items::ItemInfo*</a> item, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Called on the calling thread</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<p>D2RLoader calls this function before the enumeration call returns. On the game thread it visits server items. On the UI thread outside a game callback it visits client items. Returning an invalid value ends the enumeration with CallbackFault.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that started the enumeration.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/item-info">const Items::ItemInfo*</a> item<br>A non-null pointer to a copy of the item information. The copy is valid only during this callback.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer supplied to the enumeration call. It may be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/iteration-action">IterationAction</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Continue</span></td><td>Visit the next matching item, if any.</td></tr>
<tr><td><span class="d2rl-type">Stop</span></td><td>End the enumeration successfully.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/inventory/for-each-ground-item">InventoryService.forEachGroundItem</a></li>
<li><a href="/en/sdk/api/services/inventory/for-each-inventory-item">InventoryService.forEachInventoryItem</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/inventory">All types of D2RLPlugin/inventory.h</a></p>

