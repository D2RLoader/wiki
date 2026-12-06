---
title: CombatService.registerCrushingBlowListener
description: Registers a listener that can change how much life Crushing Blow removes.
published: true
date: '2026-12-06T22:23:21.315Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:23:21.315Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/combat/result">Result</a> registerCrushingBlowListener( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/combat/crushing-blow-listener">const CrushingBlowListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/combat">ListenerHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<p>This covers the item stat, Mirrored Blades, and native calls to the shared Crushing Blow function. Set damage in 8.8 fixed-point units. A value of 256 removes one hit point. Negative damage counts as zero. Zero cancels the proc. Changing nonzero damage to zero also stops the remaining listeners.</p>

<p>Combat callbacks run on the host's game thread, including in single-player and on a headless server. Higher priority runs first. Equal priority runs in registration order. Each listener sees earlier accepted changes. D2RLoader ignores changes from a callback that faults and logs the fault. Game and unit pointers are valid only during the callback. Do not free units or start a new effect on the same target from the callback. A registration made during load starts after load succeeds. D2RLoader removes it when the plugin unloads.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/combat/crushing-blow-listener">const CrushingBlowListener*</a> listener<br>The listener to copy. Set structSize to CrushingBlowListenerSize and set flags and reserved to zero.</div></div>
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

