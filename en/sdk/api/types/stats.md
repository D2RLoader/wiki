---
title: Types of stats.h
description: >-
  The types of D2RLPlugin/stats.h: 2 structs, 2 enums, 1 callback type, 1
  handle.
published: true
date: '2026-12-06T23:09:18.730Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:18.730Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/stats/stat-rule">Stats::StatRule</a></td><td>Defines a rule for the effective value of one stat. The plugin fills this structure before registerStatRule.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/stats/stat-rule-event">Stats::StatRuleEvent</a></td><td>Describes one stat calculation. D2RLoader fills this structure for each matching rule callback.</td><td>0.4.0</td></tr>
</tbody></table>

<h2>Enums</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/stats/result">Stats::Result</a></td><td>Reports the outcome of a StatService call.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/stats/value-kind">Stats::ValueKind</a></td><td>Selects which value readUnitStat reads for one stat and layer.</td><td>0.4.0</td></tr>
</tbody></table>

<h2>Callback types</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/stats/stat-rule-callback">Stats::StatRuleCallback</a></td><td>Lets a plugin change the proposed effective value of a stat during its calculation.</td><td>0.4.0</td></tr>
</tbody></table>

<h2>Handles</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Stats::RuleHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a stat rule that D2RLoader registered for a plugin. InvalidHandle identifies no rule.</td><td>0.4.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

