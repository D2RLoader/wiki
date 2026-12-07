---
title: CombatService
description: The 8 functions of CombatService, declared in D2RLPlugin/combat.h.
published: true
date: '2026-12-07T01:37:09.527Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:23:19.408Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/combat">Types of combat.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/combat/result">Result</a> CombatService.<a href="/en/sdk/api/services/combat/register-crushing-blow-listener">registerCrushingBlowListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/combat/crushing-blow-listener">const CrushingBlowListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/combat">ListenerHandle*</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Registers a listener that can change how much life Crushing Blow removes.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/combat/result">Result</a> CombatService.<a href="/en/sdk/api/services/combat/register-damage-listener">registerDamageListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/combat/damage-listener">const DamageListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/combat">ListenerHandle*</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Registers a listener that can change one damage type of a hit after resistance and absorb, before the hit total.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/combat/result">Result</a> CombatService.<a href="/en/sdk/api/services/combat/register-item-effect-listener">registerItemEffectListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/combat/item-effect-listener">const ItemEffectListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/combat">ListenerHandle*</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Registers a listener that can skip a game effect handler before it runs.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/combat/result">Result</a> CombatService.<a href="/en/sdk/api/services/combat/register-proc-cast-listener">registerProcCastListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/combat/proc-cast-listener">const ProcCastListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/combat">ListenerHandle*</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Registers a listener that can cancel an item skill proc and receive its result.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/combat/result">Result</a> CombatService.<a href="/en/sdk/api/services/combat/register-reflected-damage-listener">registerReflectedDamageListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/combat/reflected-damage-listener">const ReflectedDamageListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/combat">ListenerHandle*</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Registers a listener that can change damage an item stat returns to the attacker before the game applies it.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/combat/result">Result</a> CombatService.<a href="/en/sdk/api/services/combat/register-skill-cost-listener">registerSkillCostListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/combat/skill-cost-listener">const SkillCostListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/combat">ListenerHandle*</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Registers a listener that can change the cost of a player's skill during Check and Payment.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/combat/result">Result</a> CombatService.<a href="/en/sdk/api/services/combat/register-timed-state-listener">registerTimedStateListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/combat/timed-state-listener">const TimedStateListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/combat">ListenerHandle*</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Registers a listener that can change a timed state after curse resistance and immunity checks. This includes Open Wounds, Slow, curses, burn, and poison.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/combat/result">Result</a> CombatService.<a href="/en/sdk/api/services/combat/unregister-listener">unregisterListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/combat">ListenerHandle</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Removes a combat listener that belongs to the calling plugin.</p>
</div>

