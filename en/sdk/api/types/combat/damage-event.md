---
title: Combat::DamageEvent
description: >-
  Describes one damage component of a hit. D2RLoader fills the event after the
  resistance step, including any absorb that the step applies, and before the
  game adds the components to the total damage.
published: true
date: '2026-12-06T23:08:29.717Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:29.717Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<p>Only types with positive damage before resistance send an event. A listener can still see a hit on an immune target. Amounts use the game's 8.8 fixed-point format. A value of 256 is one hit point.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of the event in bytes. D2RLoader sets it to DamageEventSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Event flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">type</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/combat/damage-type">DamageType</a></td><td>The damage component that this event describes. Poison is damage the game applies over time.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. D2RLoader sets it to zero.</td></tr>
<tr><td><span class="d2rl-name">attacker</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/unit-identity">Lifecycle::UnitIdentity</a></td><td>The identity of the unit that dealt the hit, including the missile for a missile hit. Its type is Invalid if the game supplies no attacker.</td></tr>
<tr><td><span class="d2rl-name">target</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/unit-identity">Lifecycle::UnitIdentity</a></td><td>The identity of the defender that receives the hit.</td></tr>
<tr><td><span class="d2rl-name">game</span></td><td><span class="d2rl-type">void*</span></td><td>The native Game pointer from the resistance calculation.</td></tr>
<tr><td><span class="d2rl-name">attackerUnit</span></td><td><span class="d2rl-type">void*</span></td><td>The native Unit pointer for the source of the hit, or null if the game supplies no attacker.</td></tr>
<tr><td><span class="d2rl-name">targetUnit</span></td><td><span class="d2rl-type">void*</span></td><td>The native Unit pointer for the defender.</td></tr>
<tr><td><span class="d2rl-name">baseDamage</span></td><td><span class="d2rl-type">int32_t</span></td><td>The positive amount of this component before resistance, in 8.8 fixed point.</td></tr>
<tr><td><span class="d2rl-name">damage</span></td><td><span class="d2rl-type">int32_t</span></td><td>The amount the game will use for this component, in 8.8 fixed point. The listener can change it. A negative edit counts as zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/combat/damage-callback">Combat::DamageCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/combat">All types of D2RLPlugin/combat.h</a></p>

