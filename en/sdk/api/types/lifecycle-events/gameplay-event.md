---
title: Lifecycle::GameplayEvent
description: >-
  Holds one local gameplay notification. D2RLoader fills this structure for the
  listener.
published: true
date: '2026-12-06T23:08:58.676Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:58.676Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/lifecycle_events.h</span></div>

<p>The event pointer is valid only until the listener returns. See kind for the meaning of its values.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. D2RLoader sets it to GameplayEventSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Gameplay event flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">kind</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/gameplay-event-kind">GameplayEventKind</a></td><td>The kind of event that occurred. It also determines which fields have a value for that event.</td></tr>
<tr><td><span class="d2rl-name">playerId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The native local player unit ID. GameLeft gives the last observed player ID, if available. GameJoined, or GameLeft without an available player ID, uses InvalidUnitId.</td></tr>
<tr><td><span class="d2rl-name">sessionGeneration</span></td><td><span class="d2rl-type">uint64_t</span></td><td>Identifies the session described by the event. GameLeft carries the generation of the old session. A new generation makes player and item handles from the old session invalid.</td></tr>
<tr><td><span class="d2rl-name">previousValue</span></td><td><span class="d2rl-type">int32_t</span></td><td>The prior zero-based act number, area level ID, character level, or town status, according to kind. The first ActChanged, LevelChanged, and TownChanged for the player use -1. Other kinds that do not use it give zero.</td></tr>
<tr><td><span class="d2rl-name">currentValue</span></td><td><span class="d2rl-type">int32_t</span></td><td>The new zero-based act number for ActChanged, native area level ID for LevelChanged, or level for PlayerLevelChanged. TownChanged uses 1 for a town and 0 outside. Stock town level IDs are 1, 40, 75, 103, and 109. D2RLoader also recognizes registered towns. Kinds that do not use this field give zero.</td></tr>
<tr><td><span class="d2rl-name">difficulty</span></td><td><span class="d2rl-type">uint32_t</span></td><td>For QuestCompleted, the quest difficulty: 0 for Normal, 1 for Nightmare, or 2 for Hell. Other kinds give zero.</td></tr>
<tr><td><span class="d2rl-name">questRecordId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The zero-based quest state row for QuestCompleted. Other kinds give zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/lifecycle-events/gameplay-event-callback">Lifecycle::GameplayEventCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/lifecycle-events">All types of D2RLPlugin/lifecycle_events.h</a></p>

