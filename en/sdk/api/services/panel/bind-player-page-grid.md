---
title: PanelService.bindPlayerPageGrid
description: >-
  Connects an InventoryGridWidget child of a registered panel to a custom player
  page.
published: true
date: '2026-12-06T23:08:17.694Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:17.694Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> bindPlayerPageGrid( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/panels/player-page-grid-binding">const PlayerPageGridBinding*</a> binding )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>UI thread</span><span>Load only</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/panels.h</span></div>

<p>Call while the plugin loads, on the thread that registered the panel. Both registrations must still be staged. D2RLoader copies childName and applies the binding when the panel opens. Each panel accepts one binding. Use the exact name of a direct child, for example charm-inv/InventoryGrid. D2RLoader does not expose native pointers.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/panels/player-page-grid-binding">const PlayerPageGridBinding*</a> binding<br>The descriptor. Set structSize to PlayerPageGridBindingSize and flags to zero. Both handles must belong to this plugin. childName is a null-terminated string of 1 to 64 printable ASCII characters.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader saved the binding for use when the panel opens.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>The panel already has a binding.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>flags is not zero.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The panel or page registration is missing.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>A different plugin owns the panel or page.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>binding is null, structSize is too small, a handle is invalid, or childName is invalid.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The plugin is active, either registration is not staged, or the call came from the wrong thread.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not obtain access to a loading or active plugin for context.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>An exception prevented D2RLoader from checking the page or saving the binding.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault, for example while reading the descriptor or childName.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/panel">All functions of PanelService</a></p>

