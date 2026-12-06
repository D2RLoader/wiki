---
title: PanelService.unregisterChildLayout
description: >-
  Removes a child layout registration from future layout loads. Widgets already
  loaded stay until D2R reloads the stock panel or restarts.
published: true
date: '2026-12-06T23:08:18.811Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:18.811Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> unregisterChildLayout( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/panels">ChildLayoutHandle</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>UI thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/panels.h</span></div>

<p>While the registration is staged, call from the thread that registered it. After that, use the thread D2RLoader recorded when it first made panel registrations active.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/panels">ChildLayoutHandle</a> handle<br>The child layout registration owned by this plugin.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader removed the registration.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No child layout registration has this handle.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The registration belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null or handle is InvalidChildLayoutHandle.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call came from the wrong thread.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not obtain access to the plugin for context.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>An exception prevented D2RLoader from removing the registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a structured exception during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/panel">All functions of PanelService</a></p>

