---
title: Stats::StatRuleEvent
description: >-
  Describes one stat calculation. D2RLoader fills this structure for each
  matching rule callback.
published: true
date: '2026-12-06T23:09:19.360Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:19.360Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/stats.h</span></div>

<p>The structure and ownerUnit are valid only during the callback. D2RLoader uses only changes to value.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. D2RLoader sets it to StatRuleEventSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>D2RLoader sets StatRuleClientUnit for a client copy of a unit. Otherwise it sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">statId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The ItemStatCost.txt row ID of the stat that D2RLoader is calculating, from 0 to MaxStatId.</td></tr>
<tr><td><span class="d2rl-name">layer</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's parameter for this stat, such as the skill ID for a skill bonus. Most stats use layer zero.</td></tr>
<tr><td><span class="d2rl-name">owner</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/unit-identity">Lifecycle::UnitIdentity</a></td><td>The unit type, unit ID, and class ID of the player or monster that owns the stat.</td></tr>
<tr><td><span class="d2rl-name">ownerUnit</span></td><td><span class="d2rl-type">void*</span></td><td>The game Unit object that owns the stat. This pointer is non-null and valid only during the callback.</td></tr>
<tr><td><span class="d2rl-name">nativeValue</span></td><td><span class="d2rl-type">int32_t</span></td><td>The result of the game's calculation before D2RLoader applies plugin rules for this stat.</td></tr>
<tr><td><span class="d2rl-name">value</span></td><td><span class="d2rl-type">int32_t</span></td><td>The proposed effective value. The first callback receives nativeValue. Later callbacks receive the last accepted value. Change this field to supply a new value or leave it unchanged to keep the current value.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/stats/stat-rule-callback">Stats::StatRuleCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/stats">All types of D2RLPlugin/stats.h</a></p>

