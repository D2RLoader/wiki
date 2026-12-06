---
title: Encounters::HeraldDecision
description: >-
  Describes a replacement Herald. The plugin fills the fields it needs in
  decideHerald. D2RLoader starts with no flags set and no custom minions. Leave
  flags zero to decline a replacement. The decision pointer is valid only during
  the callback.
published: true
date: '2026-12-06T23:08:40.856Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:40.856Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/encounters.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. D2RLoader sets it to HeraldDecisionSize. Keep it at least this large.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Set HeraldDecisionReplace to select a replacement. The other HeraldDecision bits control its loot source, boss health bonus, modifier policy, and prime evil threat mark. Use plugin ABI 5 or newer for HeraldDecisionMarkPrimeEvil.</td></tr>
<tr><td><span class="d2rl-name">replacementMonsterIndex</span></td><td><span class="d2rl-type">int32_t</span></td><td>The replacement's MonStats.txt row, from 0 to 32,767. The initial value is -1, which names no row.</td></tr>
<tr><td><span class="d2rl-name">minionCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of custom minions in the replacement's active tier, from 0 to 3. Zero requests none.</td></tr>
<tr><td><span class="d2rl-name">minionMonsterIndices</span></td><td><span class="d2rl-type">int32_t[3]</span></td><td>The MonStats.txt row for each minion. Supply valid rows in the first minionCount entries.</td></tr>
<tr><td><span class="d2rl-name">treasureClassMonsterIndex</span></td><td><span class="d2rl-type">int32_t</span></td><td>The MonStats.txt row to use for terrorized unique loot when HeraldDecisionOverrideTreasureClass is set. If that row has no such treasure class for the difficulty, D2RLoader uses the native loot selection.</td></tr>
<tr><td><span class="d2rl-name">bossHealthBoostPercent</span></td><td><span class="d2rl-type">int32_t</span></td><td>The added health percentage for a boss replacement with HeraldDecisionOverrideBossHealth set. Zero disables the boost. D2RLoader rejects negative values and can limit the boost to fit the health stat.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for a later SDK release. Keep it zero.</td></tr>
<tr><td><span class="d2rl-name">modifiers</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/encounters/modifier-policy">ModifierPolicy</a></td><td>The policy for added modifiers, auras, and damage when HeraldDecisionOverrideModifiers is set.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/encounters/decide-herald-fn">Encounters::DecideHeraldFn</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/encounters">All types of D2RLPlugin/encounters.h</a></p>

