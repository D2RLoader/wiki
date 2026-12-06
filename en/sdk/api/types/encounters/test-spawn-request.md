---
title: Encounters::TestSpawnRequest
description: >-
  Describes a test encounter to spawn near the player. The plugin fills it
  before calling runTestSpawn.
published: true
date: '2026-12-06T23:08:41.725Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:41.725Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/encounters.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. Set it to TestSpawnRequestSize.</td></tr>
<tr><td><span class="d2rl-name">action</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/encounters/test-action">TestAction</a></td><td>The kind of test encounter to spawn.</td></tr>
<tr><td><span class="d2rl-name">monsterIndex</span></td><td><span class="d2rl-type">int32_t</span></td><td>A valid MonStats.txt row for the two group actions. HeraldReplacement selects its monster through decideHerald.</td></tr>
<tr><td><span class="d2rl-name">count</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of clones to attempt after the first monster. Supply 1 to 32 for a group action. HeraldReplacement ignores this count and requests one monster.</td></tr>
<tr><td><span class="d2rl-name">act</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The act number for decideHerald. Zero uses the act of the player's area, starting at 1. Group actions ignore it.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t[3]</span></td><td>Reserved for a later SDK release. Keep it zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/encounter/run-test-spawn">EncounterService.runTestSpawn</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/encounters">All types of D2RLPlugin/encounters.h</a></p>

