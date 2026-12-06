---
title: Combat::TimedStateEvent
description: >-
  Describes a timed state before the game applies it. D2RLoader fills the event
  after curse resistance and immunity checks, but before it decides what to do
  with an existing state.
published: true
date: '2026-12-06T23:08:33.185Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:33.185Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<p>The listener can change value, duration, action, and the level of an ordinary state. For burn and poison, a value or duration of zero or less prevents the application, as Reject does. With stacking poison, the existing state matches the source, skill ID, level, and contributor ID.</p>

<p>D2RLoader 1.4.1 added the fields from difficulty through sourceRootOwnerUnit and support for changing level. Before accessing those fields, call HasTimedStateEventField with TimedStateEventRootOwnerFieldEnd. Older versions send a smaller event and ignore changes to level.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The event size in bytes. Use it to check which fields D2RLoader supplied.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Event flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">origin</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/combat/origin">Origin</a></td><td>The path that started the state application.</td></tr>
<tr><td><span class="d2rl-name">stateId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's ID for the state to apply. Burn is 115 and poison is 2.</td></tr>
<tr><td><span class="d2rl-name">source</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/unit-identity">Lifecycle::UnitIdentity</a></td><td>The identity of the unit that caused the state. Its type is Invalid if there is no source.</td></tr>
<tr><td><span class="d2rl-name">target</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/unit-identity">Lifecycle::UnitIdentity</a></td><td>The identity of the unit that receives the state.</td></tr>
<tr><td><span class="d2rl-name">game</span></td><td><span class="d2rl-type">void*</span></td><td>The native Game object for the state application.</td></tr>
<tr><td><span class="d2rl-name">sourceUnit</span></td><td><span class="d2rl-type">void*</span></td><td>The native Unit object for the source, or null if there is no source.</td></tr>
<tr><td><span class="d2rl-name">targetUnit</span></td><td><span class="d2rl-type">void*</span></td><td>The native Unit object that receives the state.</td></tr>
<tr><td><span class="d2rl-name">skillId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's skill ID for the effect. Burn supplies zero. Poison supplies the skill ID of the hit.</td></tr>
<tr><td><span class="d2rl-name">level</span></td><td><span class="d2rl-type">int32_t</span></td><td>The level to store with the state. A listener can use it to store a count for an ordinary state. With Native and the same skill, the new level determines whether to refresh, reject, or replace the state. Burn supplies zero. Poison supplies the level of the hit, which can identify a stack. D2RLoader ignores edits to level for burn and poison.</td></tr>
<tr><td><span class="d2rl-name">statId</span></td><td><span class="d2rl-type">int32_t</span></td><td>The game's ID for the stat that the state changes, or -1 if there is none. Burn and poison use stat 74.</td></tr>
<tr><td><span class="d2rl-name">value</span></td><td><span class="d2rl-type">int32_t</span></td><td>The new value of the stat. For burn and poison, it is positive damage per frame in 8.8 fixed point, where 256 is one hit point. The listener can change this value.</td></tr>
<tr><td><span class="d2rl-name">duration</span></td><td><span class="d2rl-type">int32_t</span></td><td>The duration in game frames, at 25 frames per second. The listener can change it. Negative edits count as zero. Zero gives a new ordinary state no expiry and leaves the expiry of a refreshed ordinary state unchanged.</td></tr>
<tr><td><span class="d2rl-name">hasExisting</span></td><td><span class="d2rl-type">uint32_t</span></td><td>One if the target has a matching state, zero otherwise.</td></tr>
<tr><td><span class="d2rl-name">existingValue</span></td><td><span class="d2rl-type">int32_t</span></td><td>The matching state's stat value, or zero if there is no matching state or no stat. For burn and poison, it is the existing damage per frame in 8.8 fixed point.</td></tr>
<tr><td><span class="d2rl-name">existingFramesLeft</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The matching state's remaining game frames, or zero if there is no future expiry or no matching state.</td></tr>
<tr><td><span class="d2rl-name">action</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/combat/state-action">StateAction</a></td><td>The rule to use for the state application. D2RLoader starts with Native. The listener can change it.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. D2RLoader sets it to zero.</td></tr>
<tr><td><span class="d2rl-name">difficulty</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's difficulty. Zero is Normal, one is Nightmare, and two is Hell. <span class="d2rl-since">Since SDK 0.5.0</span> <span class="d2rl-new">NEW</span></td></tr>
<tr><td><span class="d2rl-name">existingLevel</span></td><td><span class="d2rl-type">int32_t</span></td><td>The matching state's stored level. Burn and events without a matching state supply zero. <span class="d2rl-since">Since SDK 0.5.0</span> <span class="d2rl-new">NEW</span></td></tr>
<tr><td><span class="d2rl-name">sourceRootOwner</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/unit-identity">Lifecycle::UnitIdentity</a></td><td>The identity of the root owner. D2RLoader first resolves a missile to its shooter if it can find the shooter. It then follows up to 16 monster owners, including owners of minions, summons, and hirelings. A player's summon or its missile can resolve to the player. With no owner, this is the source itself. With no source, the type is Invalid. <span class="d2rl-since">Since SDK 0.5.0</span> <span class="d2rl-new">NEW</span></td></tr>
<tr><td><span class="d2rl-name">sourceRootOwnerUnit</span></td><td><span class="d2rl-type">void*</span></td><td>The native Unit object for sourceRootOwner, or null if there is no source. <span class="d2rl-since">Since SDK 0.5.0</span> <span class="d2rl-new">NEW</span></td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/combat/timed-state-callback">Combat::TimedStateCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/combat">All types of D2RLPlugin/combat.h</a></p>

