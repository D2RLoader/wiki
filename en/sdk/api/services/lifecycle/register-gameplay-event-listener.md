---
title: LifecycleService.registerGameplayEventListener
description: Registers a listener for one kind of local gameplay event.
published: true
date: '2026-12-07T00:59:39.823Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:10.845Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/result">Result</a> registerGameplayEventListener( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/gameplay-event-listener">const GameplayEventListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events">ListenerHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Any thread</span><span>Load only</span><span>API v0.2.0</span><span>D2RLPlugin/lifecycle_events.h</span></div>

<p>Events cover joining and leaving a game, local player readiness, changes to act, area, town status, and character level, quest completion, and resurrection. GameplayEventKind and GameplayEvent describe each event and its values.</p>

<p>D2RLoader calls listeners in registration order. Register a listener for each kind that you need. D2RLoader removes the listeners when the plugin unloads.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The non-null plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/gameplay-event-listener">const GameplayEventListener*</a> listener<br>A non-null pointer to the listener description, including the event kind. userData may be null.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events">ListenerHandle*</a> handle<br>A non-null pointer that receives the listener handle on success.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader registered the listener and wrote its handle.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>flags or reserved is not zero, or kind is not supported.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The plugin is already active.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>A pointer argument or callback is null, or structSize in bytes is below GameplayEventListenerRequiredSize.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get access to a loading or active plugin for this context.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>An internal exception prevented registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>A fault occurred during the call, for example when D2RLoader read listener or wrote handle.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/lifecycle">All functions of LifecycleService</a></p>

