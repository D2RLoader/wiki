---
title: Lifecycle::UnitIdentity
description: >-
  Holds a copy of a unit's identity. D2RLoader fills it from the game unit
  without exposing a pointer to that unit.
published: true
date: '2026-12-06T23:08:59.846Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:59.846Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/lifecycle_events.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">type</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/unit-type">UnitType</a></td><td>The native unit type, or UnitType::Invalid if no unit is available.</td></tr>
<tr><td><span class="d2rl-name">id</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The native unit ID, or InvalidUnitId if no unit is available.</td></tr>
<tr><td><span class="d2rl-name">classId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The native class ID for this unit type, or InvalidUnitId if no unit is available.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. D2RLoader sets this field to zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/combat/crushing-blow-event">Combat::CrushingBlowEvent</a></li>
<li><a href="/en/sdk/api/types/combat/damage-event">Combat::DamageEvent</a></li>
<li><a href="/en/sdk/api/types/combat/item-effect-event">Combat::ItemEffectEvent</a></li>
<li><a href="/en/sdk/api/types/combat/proc-cast-event">Combat::ProcCastEvent</a></li>
<li><a href="/en/sdk/api/types/combat/reflected-damage-event">Combat::ReflectedDamageEvent</a></li>
<li><a href="/en/sdk/api/types/combat/skill-cost-event">Combat::SkillCostEvent</a></li>
<li><a href="/en/sdk/api/types/combat/timed-state-event">Combat::TimedStateEvent</a></li>
<li><a href="/en/sdk/api/types/lifecycle-events/monster-death-event">Lifecycle::MonsterDeathEvent</a></li>
<li><a href="/en/sdk/api/types/stats/stat-rule-event">Stats::StatRuleEvent</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/lifecycle-events">All types of D2RLPlugin/lifecycle_events.h</a></p>

