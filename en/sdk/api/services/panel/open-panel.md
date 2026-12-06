---
title: PanelService.openPanel
description: >-
  Opens a registered panel. If the panel has a player page binding, D2RLoader
  applies it when the panel opens.
published: true
date: '2026-12-06T23:08:18.114Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:18.114Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> openPanel( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/panels">RegistrationHandle</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>UI thread</span><span>After load</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/panels.h</span></div>

<p>The plugin and panel registration must be active. Use the thread D2RLoader recorded when it first made panel registrations active. D2RLoader tries to close the panel if the binding fails. If the panel stays open through the native open command and the binding then fails, this call returns the binding error.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/panels">RegistrationHandle</a> handle<br>The panel registration owned by this plugin.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The panel is open and any grid binding succeeded.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The registration is missing, D2R could not find or load the panel, or the page or grid is missing.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The local player is a corpse or uses AdvancedStash, or the page number, page dimensions, or grid cell size cannot be used for the binding.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>The panel registration or grid binding changed or disappeared during binding.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null or handle is InvalidHandle.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>A different plugin owns the panel or the bound page.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call came from the wrong thread, the panel or bound page is not active, or D2R did not reach the open state.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not obtain access to an active plugin for context.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The root UI, local player, player inventory, or page is unavailable, the character version is unsupported, native UI access or binding failed, or D2RLoader caught an exception.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a structured exception during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/panel">All functions of PanelService</a></p>

