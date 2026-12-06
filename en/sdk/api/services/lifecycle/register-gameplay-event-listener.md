---
title: LifecycleService.registerGameplayEventListener
description: Registers a listener for one kind of local gameplay event.
published: true
date: '2026-12-06T23:08:10.845Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:10.845Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/result">Result</a> registerGameplayEventListener( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/gameplay-event-listener">const GameplayEventListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events">ListenerHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Any thread</span><span>Load only</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/lifecycle_events.h</span></div>

<p>Events cover joining and leaving a game, local player readiness, changes to act, area, town status, and character level, quest completion, and resurrection.</p>

<p>D2RLoader calls listeners in registration order on the UI thread. The event pointer is valid until the callback returns. Register a listener for each kind you need. D2RLoader removes the listeners when the plugin unloads.</p>

<p>ActChanged uses zero-based act numbers. LevelChanged uses area IDs. Their initial previousValue is -1. LocalPlayerReady comes before those events. The first LevelChanged waits until the area is known. TownChanged follows the LevelChanged that caused it. Its currentValue is 1 in an act town and 0 outside. The first TownChanged after LocalPlayerReady has previousValue -1. Later area changes with the same town status do not send TownChanged. PlayerLevelChanged uses character levels.</p>

<p>QuestCompleted reports a change of PrimaryGoalDone from false to true, with the difficulty and zero-based quest state row. Existing completions do not send an event when the local player becomes ready. A new sessionGeneration makes player and item handles from the previous game invalid.</p>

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
<tr><td><span class="d2rl-type">Busy</span></td><td>The plugin is already active. Register during D2RLoaderLoadPlugin.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>A pointer argument or callback is null, or structSize in bytes is below GameplayEventListenerRequiredSize.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get access to a loading or active plugin for this context.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>An internal exception prevented registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>A fault occurred during the call, such as when it read listener or wrote handle.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/lifecycle">All functions of LifecycleService</a></p>

