---
title: LifecycleService.registerMonsterDeathListener
description: Registers a listener for monster deaths after D2R processes the normal drop.
published: true
date: '2026-12-06T23:08:10.980Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:10.980Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/result">Result</a> registerMonsterDeathListener( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/monster-death-listener">const MonsterDeathListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events">ListenerHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Any thread</span><span>Load only</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/lifecycle_events.h</span></div>

<p>D2RLoader calls the listener on the server thread. Use the callback only to observe the death and return quickly. The event contains copies of the game ID, level ID, monster identity, and direct killer identity. The killer can be a player, a monster, a missile, or another unit type. If there is no killer, its type is UnitType::Invalid and its ID and class ID are InvalidUnitId. levelId is -1 when no level is available. The event pointer is valid until the callback returns. D2RLoader removes the listener when the plugin unloads.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The non-null plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/monster-death-listener">const MonsterDeathListener*</a> listener<br>A non-null pointer to the listener description. userData may be null.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events">ListenerHandle*</a> handle<br>A non-null pointer that receives the listener handle on success.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader registered the listener and wrote its handle.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>flags is not zero.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The plugin is already active. Register during D2RLoaderLoadPlugin.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>A pointer argument or callback is null, or structSize in bytes is below MonsterDeathListenerRequiredSize.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get access to a loading or active plugin for this context.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>An internal exception prevented registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>A fault occurred during the call, such as when it read listener or wrote handle.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/lifecycle">All functions of LifecycleService</a></p>

