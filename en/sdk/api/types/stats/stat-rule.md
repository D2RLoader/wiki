---
title: Stats::StatRule
description: >-
  Defines a rule for the effective value of one stat. The plugin fills this
  structure before registerStatRule.
published: true
date: '2026-12-06T23:09:19.054Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:19.054Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/stats.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to StatRuleSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Rule flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">priority</span></td><td><span class="d2rl-type">int32_t</span></td><td>The callback order. Higher values run first. Equal values run in registration order.</td></tr>
<tr><td><span class="d2rl-name">statId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The ItemStatCost.txt row ID of the stat to change, from 0 to MaxStatId.</td></tr>
<tr><td><span class="d2rl-name">unitMask</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The eligible unit types. Use RulePlayers, RuleMonsters, or both. Zero selects both.</td></tr>
<tr><td><span class="d2rl-name">dependencyCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of dependency stat IDs to use, from 0 to MaxDependencies. Zero means no dependencies.</td></tr>
<tr><td><span class="d2rl-name">dependencies</span></td><td><span class="d2rl-type">uint32_t[8]</span></td><td>D2RLoader recalculates the target stat when a change to one of the first dependencyCount stats propagates to the unit. Use IDs from 0 to MaxStatId. Do not include statId itself.</td></tr>
<tr><td><span class="d2rl-name">callback</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/stats/stat-rule-callback">StatRuleCallback</a></td><td>The plugin function that can change the effective value. This pointer cannot be null.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>The optional pointer that D2RLoader passes to callback unchanged.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/stat/register-stat-rule">StatService.registerStatRule</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/stats">All types of D2RLPlugin/stats.h</a></p>

