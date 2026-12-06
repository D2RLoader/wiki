---
title: EncounterService.unregisterProvider
description: Removes the encounter provider that the plugin registered.
published: true
date: '2026-12-06T23:08:03.065Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:03.065Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/encounters/result">Result</a> unregisterProvider( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/encounters">ProviderHandle</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/encounters.h</span></div>

<p>A callback can still run after this call returns if D2RLoader already selected it.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/encounters">ProviderHandle</a> handle<br>The handle from registerProvider.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/encounters/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader removed the provider.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No registered provider has this handle.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The registered provider with this handle belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not obtain access to the plugin for cleanup.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not access the provider registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/encounter">All functions of EncounterService</a></p>

