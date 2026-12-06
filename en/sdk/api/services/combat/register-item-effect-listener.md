---
title: CombatService.registerItemEffectListener
description: Registers a listener that can skip a game effect handler before it runs.
published: true
date: '2026-12-06T22:23:23.387Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:23:23.387Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/combat/result">Result</a> registerItemEffectListener( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/combat/item-effect-listener">const ItemEffectListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/combat">ListenerHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<p>ItemStatCost.txt selects the handlers in itemeventfunc1 and itemeventfunc2. Skills use the same handler table. For an item stat, argument holds the stat ID in bits 32 to 47 and the layer in the low 32 bits. Mirrored Blades sends this event as handler 16. Set action to Skip to stop the handler and the remaining listeners.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/combat/item-effect-listener">const ItemEffectListener*</a> listener<br>The listener to copy. Set structSize to ItemEffectListenerSize and flags to zero. Set handler to a value from 1 to 40 or AnyHandler for all handlers.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/combat">ListenerHandle*</a> handle<br>Receives the listener handle on success.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/combat/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader registered the listener and wrote its handle.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>handler is outside 1 to 40 and is not AnyHandler. Also returned if listener, its callback, or handle is null, or structSize is too small.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>flags is not zero.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>context is null or unknown, the plugin is not loading or active, or its lease failed.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader caught an exception while creating or saving the registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault, for example when reading listener or writing handle.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/combat">All functions of CombatService</a></p>

