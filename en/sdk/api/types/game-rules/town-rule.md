---
title: GameRules::TownRule
description: >-
  Defines a rule that can change the destination town. The plugin fills this
  structure before registerTownRule.
published: true
date: '2026-12-06T23:08:42.350Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:42.350Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.5.0</span><span>D2RLPlugin/game_rules.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to TownRuleSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Rule flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">priority</span></td><td><span class="d2rl-type">int32_t</span></td><td>The callback order. Higher values run first. Equal values run in registration order.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">callback</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/game-rules/town-rule-callback">TownRuleCallback</a></td><td>The plugin function that can choose the destination town. This pointer cannot be null.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>The optional pointer that D2RLoader passes to callback unchanged.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/game-rule/register-town-rule">GameRuleService.registerTownRule</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/game-rules">All types of D2RLPlugin/game_rules.h</a></p>

