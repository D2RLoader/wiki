---
title: Types of combat.h
description: >-
  The types of D2RLPlugin/combat.h: 14 structs, 9 enums, 7 callback types, 1
  handle.
published: true
date: '2026-12-07T01:00:32.938Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:28.969Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/combat/crushing-blow-event">Combat::CrushingBlowEvent</a></td><td>Describes a Crushing Blow before it removes life. D2RLoader fills the event, and the listener can change damage.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/crushing-blow-listener">Combat::CrushingBlowListener</a></td><td>Registers a listener for Crushing Blow from any source. The plugin fills it for registerCrushingBlowListener.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/damage-event">Combat::DamageEvent</a></td><td>Describes one damage component of a hit. D2RLoader fills the event after the resistance step, including any absorb that the step applies, and before the game adds the components to the total damage.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/damage-listener">Combat::DamageListener</a></td><td>Registers a listener for individual damage components. The plugin fills this structure for registerDamageListener.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/item-effect-event">Combat::ItemEffectEvent</a></td><td>Describes a call to an item or skill effect handler before it runs. D2RLoader fills the event. The listener can change action to skip the handler.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/item-effect-listener">Combat::ItemEffectListener</a></td><td>Registers a listener for one or all effect handlers. The plugin fills this structure for registerItemEffectListener.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/proc-cast-event">Combat::ProcCastEvent</a></td><td>Describes an item skill cast after a successful roll. D2RLoader fills the event before the cast and updates it to report the result.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/proc-cast-listener">Combat::ProcCastListener</a></td><td>Registers a listener for item skill casts. The plugin fills this structure for registerProcCastListener.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/reflected-damage-event">Combat::ReflectedDamageEvent</a></td><td>Describes damage an item stat returns to the attacker. D2RLoader fills the event before the game applies the damage. The listener can change resultFlags, damage, and duration.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/reflected-damage-listener">Combat::ReflectedDamageListener</a></td><td>Registers a listener for damage that item stats return to an attacker. The plugin fills this structure for registerReflectedDamageListener.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/skill-cost-event">Combat::SkillCostEvent</a></td><td>Describes the resource cost of a player skill. D2RLoader fills the event during the affordability check or payment.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/skill-cost-listener">Combat::SkillCostListener</a></td><td>Registers a listener for player skill costs. The plugin fills this structure for registerSkillCostListener.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/timed-state-event">Combat::TimedStateEvent</a></td><td>Describes a timed state before the game applies it. D2RLoader fills the event after curse resistance and immunity checks, but before it decides what to do with an existing state.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/timed-state-listener">Combat::TimedStateListener</a></td><td>Registers a listener for one or all timed states. The plugin fills this structure for registerTimedStateListener.</td><td>0.4.0</td></tr>
</tbody></table>

<h2>Enums</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/combat/damage-type">Combat::DamageType</a></td><td>Identifies the damage component that D2RLoader selected from the hit. These values are not game element IDs.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/item-effect-action">Combat::ItemEffectAction</a></td><td>Selects whether an item or skill effect handler runs. The listener can change this action. If a listener sets an unlisted action, D2RLoader ignores the edit.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/origin">Combat::Origin</a></td><td>Identifies the path that started a Crushing Blow or timed state effect.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/proc-action">Combat::ProcAction</a></td><td>Selects what happens to a pending item skill cast. The listener can change this action while the result is Pending. If a listener sets an unlisted action, D2RLoader ignores the edit.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/proc-result">Combat::ProcResult</a></td><td>Reports the stage or outcome of an item skill cast. D2RLoader sets this value.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/result">Combat::Result</a></td><td>Reports the outcome of registering or unregistering a combat listener.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/skill-cost-action">Combat::SkillCostAction</a></td><td>Selects who pays the cost of a skill. The listener can change this action only in Payment. In either phase, an unlisted action causes D2RLoader to ignore all edits from that call.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/skill-cost-phase">Combat::SkillCostPhase</a></td><td>Identifies which part of skill cost handling raised the event. D2RLoader sets this value.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/state-action">Combat::StateAction</a></td><td>Selects how D2RLoader applies a timed state. The listener can change this action. If a listener sets an unlisted action, D2RLoader ignores all edits from that call.</td><td>0.4.0</td></tr>
</tbody></table>

<h2>Callback types</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/combat/crushing-blow-callback">Combat::CrushingBlowCallback</a></td><td>Receives a Crushing Blow before it removes life. Change event.damage to select the amount of life to remove.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/damage-callback">Combat::DamageCallback</a></td><td>Receives a damage component after resistance. Change event.damage to select the amount that the game uses for this type.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/item-effect-callback">Combat::ItemEffectCallback</a></td><td>Receives an item or skill effect before the handler runs. Set event.action to Skip to stop that handler call.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/proc-cast-callback">Combat::ProcCastCallback</a></td><td>Receives a pending item skill cast or its final result. Only a change to action during Pending affects the cast.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/reflected-damage-callback">Combat::ReflectedDamageCallback</a></td><td>Receives reflected damage before it is applied. Change its amount, result flags, or cold duration. A later listener can restore damage that an earlier one set to zero.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/skill-cost-callback">Combat::SkillCostCallback</a></td><td>Receives a player skill cost during Check or Payment. Change the cost or resource, or take over payment during Payment.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/combat/timed-state-callback">Combat::TimedStateCallback</a></td><td>Receives a proposed timed state before D2RLoader applies it. Change its value, duration, or action, or change the level of an ordinary state.</td><td>0.4.0</td></tr>
</tbody></table>

<h2>Handles</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Combat::ListenerHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a listener that D2RLoader registered. Use it to unregister the listener from its owner plugin. InvalidHandle does not identify a listener.</td><td>0.4.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

