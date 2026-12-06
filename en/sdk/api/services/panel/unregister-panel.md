---
title: PanelService.unregisterPanel
description: >-
  Closes a panel and removes its registration. Remove any routes for the panel
  first.
published: true
date: '2026-12-06T23:08:19.084Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:19.084Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> unregisterPanel( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/panels">RegistrationHandle</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>UI thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/panels.h</span></div>

<p>While the registration is staged, call from the thread that registered it. After that, use the thread D2RLoader recorded when it first made panel registrations active. D2RLoader also removes registrations when the plugin unloads. D2R may keep the widget in its cache. Restart D2R to test changes to the layout JSON.</p>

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
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader removed the registration.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>A controller route still refers to the panel.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>The registration changed or disappeared during the close.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No panel registration has this handle.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The registration belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null or handle is InvalidHandle.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call came from the wrong thread, or D2R did not reach the closed state.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not obtain access to the plugin for context.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The root UI is absent, native UI access failed, or an exception prevented removal.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a structured exception during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/panel">All functions of PanelService</a></p>

