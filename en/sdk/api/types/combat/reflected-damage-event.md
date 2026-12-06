---
title: Combat::ReflectedDamageEvent
description: >-
  Describes damage an item stat returns to the attacker. D2RLoader fills the
  event before the game applies the damage. The listener can change resultFlags,
  damage, and duration.
published: true
date: '2026-12-06T23:08:31.741Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:31.741Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of the event in bytes. D2RLoader sets it to ReflectedDamageEventSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Event flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">handler</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's handler index: 6 for physical, 10 for lightning, 11 for fire, or 12 for cold.</td></tr>
<tr><td><span class="d2rl-name">resultFlags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's damage result flags. D2RLoader starts with NativeReflectedResultFlags. A listener can change them. If the value is above 0xFFFF, D2RLoader ignores all edits from that call.</td></tr>
<tr><td><span class="d2rl-name">owner</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/unit-identity">Lifecycle::UnitIdentity</a></td><td>The identity of the unit with the item stat that reflects the damage.</td></tr>
<tr><td><span class="d2rl-name">attacker</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/unit-identity">Lifecycle::UnitIdentity</a></td><td>The identity of the original attacker, which receives the reflected damage.</td></tr>
<tr><td><span class="d2rl-name">game</span></td><td><span class="d2rl-type">void*</span></td><td>The native Game object in which the damage is reflected.</td></tr>
<tr><td><span class="d2rl-name">ownerUnit</span></td><td><span class="d2rl-type">void*</span></td><td>The native Unit object that supplies the reflected damage.</td></tr>
<tr><td><span class="d2rl-name">attackerUnit</span></td><td><span class="d2rl-type">void*</span></td><td>The native Unit object that takes the reflected damage.</td></tr>
<tr><td><span class="d2rl-name">damage</span></td><td><span class="d2rl-type">int32_t</span></td><td>The damage to apply in the game's 8.8 fixed-point format, where 256 is one hit point. The listener can edit it. After all listeners run, zero or a negative value prevents the damage.</td></tr>
<tr><td><span class="d2rl-name">duration</span></td><td><span class="d2rl-type">int32_t</span></td><td>The cold duration in game frames. Only handler 12 uses it. Other handlers start with zero. The listener can change it. Negative edits count as zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/combat/reflected-damage-callback">Combat::ReflectedDamageCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/combat">All types of D2RLPlugin/combat.h</a></p>

