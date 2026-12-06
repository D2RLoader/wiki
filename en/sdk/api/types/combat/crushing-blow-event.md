---
title: Combat::CrushingBlowEvent
description: >-
  Describes a Crushing Blow before it removes life. D2RLoader fills the event,
  and the listener can change damage.
published: true
date: '2026-12-06T23:08:29.300Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:29.300Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<p>Life values use the game's 8.8 fixed-point format. A value of 256 is one hit point. If the effect is not cancelled, D2RLoader writes the remaining life, marks a kill when damage result data is available, and shows the Crushing Blow overlay when damage is positive.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of the event in bytes. D2RLoader sets it to CrushingBlowEventSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Event flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">origin</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/combat/origin">Origin</a></td><td>The path that triggered Crushing Blow.</td></tr>
<tr><td><span class="d2rl-name">ranged</span></td><td><span class="d2rl-type">uint32_t</span></td><td>One if the ranged rule applies, zero otherwise.</td></tr>
<tr><td><span class="d2rl-name">attacker</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/unit-identity">Lifecycle::UnitIdentity</a></td><td>The identity of the source of the hit. Its type is Invalid if there is no source.</td></tr>
<tr><td><span class="d2rl-name">target</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/unit-identity">Lifecycle::UnitIdentity</a></td><td>The identity of the unit that loses life.</td></tr>
<tr><td><span class="d2rl-name">game</span></td><td><span class="d2rl-type">void*</span></td><td>The native Game object for this hit.</td></tr>
<tr><td><span class="d2rl-name">attackerUnit</span></td><td><span class="d2rl-type">void*</span></td><td>The native Unit object for the attacker, or null if there is no source.</td></tr>
<tr><td><span class="d2rl-name">targetUnit</span></td><td><span class="d2rl-type">void*</span></td><td>The native Unit object for the target.</td></tr>
<tr><td><span class="d2rl-name">divisor</span></td><td><span class="d2rl-type">int32_t</span></td><td>The positive divisor for the target's life, after target type, boss, player count, and ranged adjustments.</td></tr>
<tr><td><span class="d2rl-name">life</span></td><td><span class="d2rl-type">int32_t</span></td><td>The target's life before this effect, in 8.8 fixed point.</td></tr>
<tr><td><span class="d2rl-name">resistance</span></td><td><span class="d2rl-type">int32_t</span></td><td>The target's physical resistance in percent, capped at 100. Only positive resistance reduces the damage.</td></tr>
<tr><td><span class="d2rl-name">nativeDamage</span></td><td><span class="d2rl-type">int32_t</span></td><td>The life that the game rule would remove after physical resistance, in 8.8 fixed point.</td></tr>
<tr><td><span class="d2rl-name">damage</span></td><td><span class="d2rl-type">int32_t</span></td><td>The life to remove, in 8.8 fixed point. D2RLoader starts with nativeDamage. The listener can change it. A negative value counts as zero. Changing nonzero damage to zero stops later listeners. Zero after all calls cancels an effect that would have done damage.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. D2RLoader sets it to zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/combat/crushing-blow-callback">Combat::CrushingBlowCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/combat">All types of D2RLPlugin/combat.h</a></p>

