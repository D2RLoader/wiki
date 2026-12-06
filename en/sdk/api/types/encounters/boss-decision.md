---
title: Encounters::BossDecision
description: >-
  Describes the changes for a monster and its clones. The plugin fills it in
  decideBoss. D2RLoader starts with no clones and no flags set. The decision
  pointer is valid only during the callback.
published: true
date: '2026-12-06T23:08:40.119Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:40.119Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/encounters.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. D2RLoader sets it to BossDecisionSize. Keep it at least this large.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>BossDecisionApplyHeraldModifiers opts into tier bonuses and added modifiers for a natural spawn. BossDecisionMarkPrimeEvil marks the monster and its clones for the prime evil threat rule. Use plugin ABI 5 or newer for this mark.</td></tr>
<tr><td><span class="d2rl-name">cloneCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of extra monsters to attempt for a natural spawn, from 0 to 32. Zero requests no clones. A HeraldBossGroup test takes the clone count from TestSpawnRequest instead.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for a later SDK release. Keep it zero.</td></tr>
<tr><td><span class="d2rl-name">reserved2</span></td><td><span class="d2rl-type">uint64_t[2]</span></td><td>Reserved for a later SDK release. Keep it zero.</td></tr>
<tr><td><span class="d2rl-name">modifiers</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/encounters/modifier-policy">ModifierPolicy</a></td><td>The added modifier, aura, and damage policy. A HeraldBossGroup test checks it and uses it for an available tier even if BossDecisionApplyHeraldModifiers is clear.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/encounters/decide-boss-fn">Encounters::DecideBossFn</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/encounters">All types of D2RLPlugin/encounters.h</a></p>

