---
title: Encounters::TestSpawnResult
description: >-
  Holds the result of a test encounter. The plugin sets structSize before
  calling runTestSpawn. D2RLoader writes this structure on Success. It can also
  write it on SpawnFailed when no monster spawns.
published: true
date: '2026-12-06T23:08:41.886Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:41.886Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/encounters.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. Set it to TestSpawnResultSize. D2RLoader writes that size back with the result.</td></tr>
<tr><td><span class="d2rl-name">requestedCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number requested: one for HeraldReplacement, or the first monster plus the requested clones.</td></tr>
<tr><td><span class="d2rl-name">spawnedCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number that spawned, excluding Herald minions. This can be less than requestedCount.</td></tr>
<tr><td><span class="d2rl-name">heraldTier</span></td><td><span class="d2rl-type">int32_t</span></td><td>The game's active Herald tier when the test starts.</td></tr>
<tr><td><span class="d2rl-name">levelId</span></td><td><span class="d2rl-type">int32_t</span></td><td>The game's level ID for the player's area.</td></tr>
<tr><td><span class="d2rl-name">monsterIndex</span></td><td><span class="d2rl-type">int32_t</span></td><td>The MonStats.txt row from the request. For HeraldReplacement, D2RLoader updates it before the spawn attempt.</td></tr>
<tr><td><span class="d2rl-name">monsterDataFlags</span></td><td><span class="d2rl-type">uint16_t</span></td><td>The Herald's native monster data flags, if available. Group actions leave this field zero.</td></tr>
<tr><td><span class="d2rl-name">uniqueModifierCount</span></td><td><span class="d2rl-type">uint8_t</span></td><td>The count of nonzero entries in the Herald's unique modifier slots, if available. Group actions leave this field zero.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint8_t</span></td><td>TestSpawnHealthBoostCapped marks a reduced Herald health bonus. Group actions leave this field zero.</td></tr>
<tr><td><span class="d2rl-name">uniqueModifierMask</span></td><td><span class="d2rl-type">uint32_t</span></td><td>One bit for each nonzero unique modifier ID below 32 on the Herald, if available. Group actions leave this field zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/encounter/run-test-spawn">EncounterService.runTestSpawn</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/encounters">All types of D2RLPlugin/encounters.h</a></p>

