---
title: Encounters::TestAction
description: Selects the kind of test encounter. The plugin sets it in TestSpawnRequest.
published: true
date: '2026-12-06T23:08:41.590Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:41.590Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/encounters.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">HeraldReplacement</span></td><td>1</td><td>Asks decideHerald to select one replacement. A test without a replacement fails.</td></tr>
<tr><td><span class="d2rl-type">BossClones</span></td><td>2</td><td>Spawns one monster and requests clones of the same class without calling decideBoss.</td></tr>
<tr><td><span class="d2rl-type">HeraldBossGroup</span></td><td>3</td><td>Asks decideBoss for a modifier policy and uses the clone count from TestSpawnRequest.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/encounters/test-spawn-request">Encounters::TestSpawnRequest</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/encounters">All types of D2RLPlugin/encounters.h</a></p>

