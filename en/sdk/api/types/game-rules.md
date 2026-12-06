---
title: Types of game_rules.h
description: >-
  The types of D2RLPlugin/game_rules.h: 2 structs, 1 enum, 1 callback type, 1
  handle.
published: true
date: '2026-12-06T23:08:42.025Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:42.025Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/game-rules/town-rule">GameRules::TownRule</a> <span class="d2rl-new">NEW</span></td><td>Defines a rule that can change the destination town. The plugin fills this structure before registerTownRule.</td><td>0.5.0</td></tr>
<tr><td><a href="/en/sdk/api/types/game-rules/town-rule-event">GameRules::TownRuleEvent</a> <span class="d2rl-new">NEW</span></td><td>Describes a town choice that D2RLoader gives to a rule callback for one act.</td><td>0.5.0</td></tr>
</tbody></table>

<h2>Enums</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/game-rules/result">GameRules::Result</a></td><td>Reports the outcome of a GameRuleService call.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Callback types</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/game-rules/town-rule-callback">GameRules::TownRuleCallback</a> <span class="d2rl-new">NEW</span></td><td>Lets a plugin choose the destination town during arrival processing on the game server thread.</td><td>0.5.0</td></tr>
</tbody></table>

<h2>Handles</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">GameRules::TownRuleHandle</span> = <span class="d2rl-type">uint64_t</span> <span class="d2rl-new">NEW</span></td><td>Identifies a town rule that D2RLoader registered for a plugin. Zero identifies no rule.</td><td>0.5.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

