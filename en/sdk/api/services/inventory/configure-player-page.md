---
title: InventoryService.configurePlayerPage
description: Sets the dimensions of a custom player page. Each dimension is 1 to 16 cells.
published: true
date: '2026-12-06T23:08:05.883Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:05.883Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> configurePlayerPage( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/inventory">PageRegistrationHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/inventory/player-page-configuration">const PlayerPageConfiguration*</a> configuration )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<p>Once D2R has used the native grid, changing its size returns Busy. Restart before changing it.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory">PageRegistrationHandle</a> handle<br>The page registration to configure.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/player-page-configuration">const PlayerPageConfiguration*</a> configuration<br>Non-null dimensions. Set structSize to PlayerPageConfigurationSize and flags to zero.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The page has the requested size. Repeating the same size does not change the revision.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The page is closing or faulted, or it is in use or has a locked grid when its size would change.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>flags is not zero, or either dimension is outside 1 to 16 cells.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The registration or its page slot does not exist.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The registration belongs to a different plugin or load generation.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>handle is InvalidHandle, configuration is null, or structSize is too small.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The loader could not acquire access to the plugin in its current phase.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>An internal exception prevented the configuration change.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>The loader caught a fault, for example while reading configuration.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/inventory">All functions of InventoryService</a></p>

