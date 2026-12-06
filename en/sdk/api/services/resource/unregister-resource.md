---
title: ResourceService.unregisterResource
description: >-
  Removes a resource that the calling plugin registered. The handle is no longer
  valid after removal.
published: true
date: '2026-12-06T23:08:20.625Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:20.625Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/resources/result">Result</a> unregisterResource( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/resources">RegistrationHandle</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/resources.h</span></div>

<p>The call also accepts a plugin in the Faulted or Closing phase. Removing an active string file attempts to refresh the string tables. Success confirms removal even if that refresh fails.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It cannot be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/resources">RegistrationHandle</a> handle<br>The handle of the registration to remove. It must belong to this plugin load.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/resources/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader removed the registration.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No registration has this handle. This includes handles that D2RLoader already removed.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The handle belongs to a different plugin load.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null or handle is InvalidHandle.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not acquire access to the plugin for cleanup.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>A C++ exception prevented the operation.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/resource">All functions of ResourceService</a></p>

