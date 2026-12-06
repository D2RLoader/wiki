---
title: ResourceService.getRegistrationInfo
description: Reads the state and metadata of a registration owned by the calling plugin.
published: true
date: '2026-12-06T23:08:20.330Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:20.330Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/resources/result">Result</a> getRegistrationInfo( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/resources">RegistrationHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/resources/registration-info">RegistrationInfo*</a> info )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/resources.h</span></div>

<p>The call also accepts a plugin in the Faulted or Closing phase. It writes at most the input structSize bytes and sets the output structSize to RegistrationInfoSize on success.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It cannot be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/resources">RegistrationHandle</a> handle<br>The handle of the registration to inspect. It must belong to this plugin load.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/resources/registration-info">RegistrationInfo*</a> info<br>Receives the metadata, including the size of the resource in bytes. It cannot be null. Set structSize to RegistrationInfoSize before the call.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/resources/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>info contains the registration metadata that fits in the specified size.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No registration has this handle. This includes handles that D2RLoader already removed.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The handle belongs to a different plugin load.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or info is null, handle is InvalidHandle, or structSize is smaller than RegistrationInfoRequiredSize.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not acquire access to the plugin for cleanup.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>A C++ exception prevented the operation.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call, for example while reading structSize or writing info.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/resource">All functions of ResourceService</a></p>

