---
title: Combat::SkillCostEvent
description: >-
  Describes the resource cost of a player skill. D2RLoader fills the event
  during the affordability check or payment.
published: true
date: '2026-12-06T23:08:32.488Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:32.488Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<p>Use the same rule for cost and resourceStat in both phases, so the check and payment agree. For affordability, the player needs at least the cost. A life cost without Blood Mana requires more life than the cost. The game uses its Blood Mana payment rule when the state is active and the cost still uses life.</p>

<p>Item skills that use charges send no cost event. Some free casts bypass the affordability event. The client uses separate code for its skill display. If the plugin moves a cost from mana to life, it must also handle that display.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of the event in bytes. D2RLoader sets it to SkillCostEventSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Event flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">phase</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/combat/skill-cost-phase">SkillCostPhase</a></td><td>Whether the game is checking the player's resources or paying the cost.</td></tr>
<tr><td><span class="d2rl-name">skillId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's ID for the skill whose cost is being checked or paid.</td></tr>
<tr><td><span class="d2rl-name">caster</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/unit-identity">Lifecycle::UnitIdentity</a></td><td>The identity of the player who would pay for the cast.</td></tr>
<tr><td><span class="d2rl-name">game</span></td><td><span class="d2rl-type">void*</span></td><td>The native Game pointer obtained from the caster.</td></tr>
<tr><td><span class="d2rl-name">casterUnit</span></td><td><span class="d2rl-type">void*</span></td><td>The native Unit object for the player who would pay.</td></tr>
<tr><td><span class="d2rl-name">level</span></td><td><span class="d2rl-type">int32_t</span></td><td>The skill level used to calculate the original cost.</td></tr>
<tr><td><span class="d2rl-name">cost</span></td><td><span class="d2rl-type">int32_t</span></td><td>The cost in the game's 8.8 fixed-point format, where 256 is one point of the resource. The listener can change it. A cost of zero or less deducts nothing.</td></tr>
<tr><td><span class="d2rl-name">resourceStat</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's stat ID for the resource: 6 for life or 8 for mana. D2RLoader starts with life under Blood Mana and mana otherwise. The listener can change it. Any other ID invalidates all edits from that call.</td></tr>
<tr><td><span class="d2rl-name">bloodMana</span></td><td><span class="d2rl-type">uint32_t</span></td><td>One if the caster has the Blood Mana state, zero otherwise.</td></tr>
<tr><td><span class="d2rl-name">action</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/combat/skill-cost-action">SkillCostAction</a></td><td>How to pay the cost. D2RLoader starts with Native and keeps edits only during Payment.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. D2RLoader sets it to zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/combat/skill-cost-callback">Combat::SkillCostCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/combat">All types of D2RLPlugin/combat.h</a></p>

