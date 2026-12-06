---
title: EncounterService.runTestSpawn
description: >-
  Spawns a test encounter near the player in a Terror Zone with an active Herald
  tier.
published: true
date: '2026-12-06T23:08:02.920Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:02.920Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/encounters/result">Result</a> runTestSpawn( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">D2R::Game::Client*</span> client, <a class="d2rl-type" href="/en/sdk/api/types/encounters/test-spawn-request">const TestSpawnRequest*</a> request, <a class="d2rl-type" href="/en/sdk/api/types/encounters/test-spawn-result">TestSpawnResult*</a> result )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Game thread</span><span>Any time</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/encounters.h</span></div>

<p>HeraldReplacement asks decideHerald for a replacement. An act of zero uses the act of the player's area. BossClones spawns a group without calling decideBoss. HeraldBossGroup asks decideBoss for a modifier policy. For both group actions, count is the number of clones to attempt after the first monster spawns. The count from the request takes precedence over the clone count from the provider.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">D2R::Game::Client*</span> client<br>The host's client for the player. It must not be null.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/encounters/test-spawn-request">const TestSpawnRequest*</a> request<br>The action and its settings. Set structSize to TestSpawnRequestSize. Group actions need a valid MonStats.txt row in monsterIndex and a count from 1 to 32 clones.</div></div>
<div><span class="d2rl-n">4</span><div><a class="d2rl-type" href="/en/sdk/api/types/encounters/test-spawn-result">TestSpawnResult*</a> result<br>Receives the spawn counts and encounter details. Set structSize to TestSpawnResultSize.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/encounters/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>At least one monster spawned. spawnedCount can be less than requestedCount.</td></tr>
<tr><td><span class="d2rl-type">NotInGame</span></td><td>The client has no game, no player with a movement path, or no room context.</td></tr>
<tr><td><span class="d2rl-type">NotTerrorZone</span></td><td>The player's area is not an active Terror Zone.</td></tr>
<tr><td><span class="d2rl-type">NoHeraldTier</span></td><td>The game has no active Herald tier.</td></tr>
<tr><td><span class="d2rl-type">SpawnFailed</span></td><td>No monster spawned, or an exception stopped setup of a boss group.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>A pointer argument is null, a structSize is too small, the action is unknown, the group settings are invalid, or HeraldBossGroup did not get a valid provider decision and modifier policy.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call did not come from the game thread with a current game.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not obtain access to a plugin that is loading or active.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call, for example when writing the result.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/encounter">All functions of EncounterService</a></p>

