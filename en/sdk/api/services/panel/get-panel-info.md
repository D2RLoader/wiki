---
title: PanelService.getPanelInfo
description: >-
  Reads a panel's registration and presentation states. It does not expose a
  native widget pointer.
published: true
date: '2026-12-06T23:08:17.983Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:17.983Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> getPanelInfo( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/panels">RegistrationHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/panels/panel-info">PanelInfo*</a> info )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>UI thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/panels.h</span></div>

<p>While the registration is staged, call from the thread that registered it. After that, use the thread D2RLoader recorded when it first made panel registrations active. A staged panel or a missing widget reports Closed. A widget that is visible without being active, or active without being visible, reports Unknown.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/panels">RegistrationHandle</a> handle<br>The panel registration owned by this plugin.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/panels/panel-info">PanelInfo*</a> info<br>The output buffer. Set structSize to PanelInfoSize. On success, structSize is the number of bytes written.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>info contains the panel information.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No panel registration has this handle.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The registration belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or info is null, handle is InvalidHandle, or info.structSize is too small.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call came from the wrong thread.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not obtain access to the plugin for context.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The root UI is absent for a panel that is no longer staged, or an exception prevented the read.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault, for example while reading or writing info.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/panel">All functions of PanelService</a></p>

