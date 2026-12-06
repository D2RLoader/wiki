---
title: Lifecycle::MonsterDeathEvent
description: >-
  Holds a snapshot of the monster death. D2RLoader fills it before processing
  the drop and delivers it after the drop. The event pointer is valid only until
  the listener returns.
published: true
date: '2026-12-06T23:08:59.400Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:59.400Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/lifecycle_events.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. D2RLoader sets it to MonsterDeathEventSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Death event flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">gameId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The native ID of the game in which the monster died.</td></tr>
<tr><td><span class="d2rl-name">difficulty</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The native difficulty of that game: 0 for Normal, 1 for Nightmare, or 2 for Hell.</td></tr>
<tr><td><span class="d2rl-name">levelId</span></td><td><span class="d2rl-type">int32_t</span></td><td>The native area level ID of the monster, or -1 if no level is available.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">monster</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/unit-identity">UnitIdentity</a></td><td>The identity of the dead monster. Its type is always UnitType::Monster.</td></tr>
<tr><td><span class="d2rl-name">killer</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/unit-identity">UnitIdentity</a></td><td>The identity of D2R's direct killer. It can be a player, monster, missile, or another unit type. If no killer is available, its type is UnitType::Invalid and its unit and class IDs are InvalidUnitId.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/lifecycle-events/monster-death-callback">Lifecycle::MonsterDeathCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/lifecycle-events">All types of D2RLPlugin/lifecycle_events.h</a></p>

