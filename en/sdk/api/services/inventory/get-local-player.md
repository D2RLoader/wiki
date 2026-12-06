---
title: InventoryService.getLocalPlayer
description: >-
  Gets a handle for the local client player. The handle belongs to the plugin
  and becomes stale in a new session.
published: true
date: '2026-12-06T23:08:07.043Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:07.043Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> getLocalPlayer( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle*</a> player )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>UI thread</span><span>After load</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<p>Capture the handle on the UI thread. Use it for reads on that thread or in a game-thread callback.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle*</a> player<br>Non-null output for the player handle. The loader first writes InvalidPlayerHandle.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>player has the local player handle.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>There is no local client player, or the loader could not create a handle.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or player is null.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call did not come from the UI thread.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The loader could not acquire access to an active plugin.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>The loader caught a fault, for example while writing player.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/inventory">All functions of InventoryService</a></p>

