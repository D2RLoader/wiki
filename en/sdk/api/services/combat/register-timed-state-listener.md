---
title: CombatService.registerTimedStateListener
description: >-
  Registers a listener that can change a timed state after curse resistance and
  immunity checks. This includes Open Wounds, Slow, curses, burn, and poison.
published: true
date: '2026-12-06T22:23:27.879Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:23:27.879Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/combat/result">Result</a> registerTimedStateListener( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/combat/timed-state-listener">const TimedStateListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/combat">ListenerHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<p>Set value, duration, or action. Duration is in game frames. There are 25 frames per second. Reject stops the state and the remaining listeners. UpdateExisting writes the new value and keeps the expiry when duration is zero. Without an existing state it works like Native. ReplaceExisting replaces the state. For ordinary timed states, Native refreshes an existing state from the same skill at the same level and writes a changed value. It rejects a lower level from the same skill and otherwise replaces the state. A new state with a duration of zero does not expire.</p>

<p>For Burn (state 115) and Poison (state 2), value is damage per frame in 8.8 fixed-point units. Zero or less for value or duration applies no state. Native refreshes only when the new damage is at least as high. UpdateExisting can also write lower damage. Stacking poison matches the source, skill ID, level, and contributor ID.</p>

<p>From D2RLoader 1.4.1, a listener can also change level on ordinary timed states. Burn and poison ignore a changed level. Use HasTimedStateEventField with TimedStateEventRootOwnerFieldEnd before using the new event fields.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/combat/timed-state-listener">const TimedStateListener*</a> listener<br>The listener to copy. Set structSize to TimedStateListenerSize and flags to zero. Set stateId to one state or AnyState for all states.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/combat">ListenerHandle*</a> handle<br>Receives the listener handle on success.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/combat/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader registered the listener and wrote its handle.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>flags is not zero.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>listener, its callback, or handle is null, or structSize is too small.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>context is null or unknown, the plugin is not loading or active, or its lease failed.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader caught an exception while creating or saving the registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault, for example when reading listener or writing handle.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/combat">All functions of CombatService</a></p>

