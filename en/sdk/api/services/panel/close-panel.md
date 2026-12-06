---
title: PanelService.closePanel
description: Closes a registered panel without removing its registration.
published: true
date: '2026-12-06T23:08:17.850Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:17.850Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> closePanel( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/panels">RegistrationHandle</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>UI thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/panels.h</span></div>

<p>Use the thread D2RLoader recorded when it first made panel registrations active. The registration must be Active or Closing. A staged panel cannot close, even though the plugin can call while it loads.</p>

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
<tr><td><span class="d2rl-type">Success</span></td><td>The panel is closed or there is no cached widget for it.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No panel registration has this handle.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The registration belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null or handle is InvalidHandle.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call came from the wrong thread, the registration is neither Active nor Closing, or D2R did not reach the closed state.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not obtain access to the plugin for context.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The root UI is absent, native UI access failed, or an exception prevented the close.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a structured exception during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/panel">All functions of PanelService</a></p>

