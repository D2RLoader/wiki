---
title: CombatService.registerReflectedDamageListener
description: >-
  Registers a listener that can change damage an item stat returns to the
  attacker before the game applies it.
published: true
date: '2026-12-06T22:23:25.475Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:23:25.475Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/combat/result">Result</a> registerReflectedDamageListener( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/combat/reflected-damage-listener">const ReflectedDamageListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/combat">ListenerHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<p>This covers handlers 6 (physical), 10 (lightning), 11 (fire), and 12 (cold). Set damage in 8.8 fixed-point units. A value of 256 is one hit point. Only cold uses duration, in game frames. Set resultFlags to at most 0xFFFF. The retail flags are NativeReflectedResultFlags (0x4021). If damage is zero or less after all listeners, the game applies no damage. Later listeners can still change damage that an earlier listener removed.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/combat/reflected-damage-listener">const ReflectedDamageListener*</a> listener<br>The listener to copy. Set structSize to ReflectedDamageListenerSize and flags and reserved to zero.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/combat">ListenerHandle*</a> handle<br>Receives the listener handle on success.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/combat/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader registered the listener and wrote its handle.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>flags or reserved is not zero.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>listener, its callback, or handle is null, or structSize is too small.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>context is null or unknown, the plugin is not loading or active, or its lease failed.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader caught an exception while creating or saving the registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault, for example when reading listener or writing handle.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/combat">All functions of CombatService</a></p>

