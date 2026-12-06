---
title: Combat::ProcCastEvent
description: >-
  Describes an item skill cast after a successful roll. D2RLoader fills the
  event before the cast and updates it to report the result.
published: true
date: '2026-12-06T23:08:31.152Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:31.152Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<p>When result is Pending, the listener can set action to Cancel. The final result is Cast, Failed, or Cancelled. D2RLoader ignores edits to a final result event. It checks the active listeners again for that event, including listeners that did not receive Pending because an earlier listener cancelled the cast. Handler 20 sends no event when ItemTgtDo requires a target but there is none.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of the event in bytes. D2RLoader sets it to ProcCastEventSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Event flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">handler</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's handler index: 20 for on hit or attack, 21 for when struck, or 30 for on death.</td></tr>
<tr><td><span class="d2rl-name">skillId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's ID for the skill. D2RLoader reads it from the item stat layer and accepts IDs up to 32,767.</td></tr>
<tr><td><span class="d2rl-name">owner</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/unit-identity">Lifecycle::UnitIdentity</a></td><td>The identity of the unit with the item stat that triggered the cast.</td></tr>
<tr><td><span class="d2rl-name">caster</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/unit-identity">Lifecycle::UnitIdentity</a></td><td>The identity of the caster. This is the owner, except that handler 20 uses the target for a skill with ItemTgtDo.</td></tr>
<tr><td><span class="d2rl-name">target</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/unit-identity">Lifecycle::UnitIdentity</a></td><td>The identity of the target unit. Its type is Invalid for a cast with no target unit.</td></tr>
<tr><td><span class="d2rl-name">game</span></td><td><span class="d2rl-type">void*</span></td><td>The native Game object in which the item effect runs.</td></tr>
<tr><td><span class="d2rl-name">ownerUnit</span></td><td><span class="d2rl-type">void*</span></td><td>The native Unit object that supplies the item stat.</td></tr>
<tr><td><span class="d2rl-name">casterUnit</span></td><td><span class="d2rl-type">void*</span></td><td>The native Unit object that will cast or attempted to cast the skill.</td></tr>
<tr><td><span class="d2rl-name">targetUnit</span></td><td><span class="d2rl-type">void*</span></td><td>The native Unit pointer for the target. It is null if the cast uses a position instead of a target unit.</td></tr>
<tr><td><span class="d2rl-name">gameFrame</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game frame at the start of Pending. The game runs at 25 frames per second.</td></tr>
<tr><td><span class="d2rl-name">level</span></td><td><span class="d2rl-type">int32_t</span></td><td>The skill level decoded from the layer of the triggering item stat.</td></tr>
<tr><td><span class="d2rl-name">statId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's ID for the item stat that triggered the skill.</td></tr>
<tr><td><span class="d2rl-name">layer</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The layer of the triggering item stat. It encodes both the skill ID and level.</td></tr>
<tr><td><span class="d2rl-name">chance</span></td><td><span class="d2rl-type">int32_t</span></td><td>The positive chance from the item stat, in percent. The cast passed a roll from 0 to 99 that was less than this value.</td></tr>
<tr><td><span class="d2rl-name">action</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/combat/proc-action">ProcAction</a></td><td>The decision for a pending cast. D2RLoader starts with Native and accepts edits only while result is Pending.</td></tr>
<tr><td><span class="d2rl-name">result</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/combat/proc-result">ProcResult</a></td><td>Pending before the cast, or the outcome after the cast or cancellation.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. D2RLoader sets it to zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/combat/proc-cast-callback">Combat::ProcCastCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/combat">All types of D2RLPlugin/combat.h</a></p>

