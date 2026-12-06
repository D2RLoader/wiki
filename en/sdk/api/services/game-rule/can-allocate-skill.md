---
title: GameRuleService.canAllocateSkill
description: >-
  Checks whether a player can spend points to raise a skill. It does not spend
  points.
published: true
date: '2026-12-06T23:08:03.388Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:03.388Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/game-rules/result">Result</a> canAllocateSkill( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a> player, <span class="d2rl-type">uint32_t</span> skillId, <span class="d2rl-type">bool*</span> allowed )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Game thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/game_rules.h</span></div>

<p>The check uses the player's class, skill prerequisites, and attribute requirements. It checks the base skill level against maxlvl in Skills.txt, or 20 if maxlvl is zero. The cost is one point unless the skill has a skpoints formula. The formula uses the current effective skill level. A negative cost does not allow allocation.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a> player<br>The player handle owned by this plugin.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">uint32_t</span> skillId<br>The skill ID in the player's skill table.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">bool*</span> allowed<br>Receives true if the player can raise the skill. It must point to writable memory.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/game-rules/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>allowed has the result of the check, which can be false.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The player's skill table has no record for skillId.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>allowed is null or player is InvalidPlayerHandle.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>player belongs to another plugin, has expired, or does not identify a player in this game.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call did not come from the game thread with a current game.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get access to the plugin. It must be loading or active.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not read the player handle table.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>context is null, D2RLoader could not write to allowed, or it caught a fault during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/game-rule">All functions of GameRuleService</a></p>

