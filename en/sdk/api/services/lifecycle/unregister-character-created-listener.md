---
title: LifecycleService.unregisterCharacterCreatedListener
description: Removes a character-created listener owned by the calling plugin.
published: true
date: '2026-12-07T00:59:40.616Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:11.114Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/result">Result</a> unregisterCharacterCreatedListener( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events">ListenerHandle</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>API v0.4.0</span><span>D2RLPlugin/lifecycle_events.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasLifecycleServiceField(service, LifecycleServiceCharacterCreatedFieldEnd)</code> is true.</p>

<p>The call waits for running callbacks to finish. A callback can remove its own listener without waiting.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The non-null plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events">ListenerHandle</a> handle<br>The handle returned by registerCharacterCreatedListener.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader removed the listener.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The handle does not name a registered character-created listener.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The listener belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null or handle is InvalidHandle.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get access to the plugin for cleanup.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader caught an internal exception during removal.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>A structured exception occurred during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/lifecycle">All functions of LifecycleService</a></p>

