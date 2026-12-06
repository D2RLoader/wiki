---
title: GameRuleService
description: The 7 functions of GameRuleService, declared in D2RLPlugin/game_rules.h.
published: true
date: '2026-12-06T23:08:03.227Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:03.227Z'
---

<table class="d2rl-functions"><thead><tr><th>Function</th><th>What it does</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/game-rule/can-allocate-skill">canAllocateSkill</a></td><td>Checks whether a player can spend points to raise a skill. It does not spend points.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/game-rule/get-max-sockets">getMaxSockets</a></td><td>Reads the maximum number of sockets for an item under the current game rules.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/game-rule/get-runtime-max-skill-level">getRuntimeMaxSkillLevel</a></td><td>Reads the maximum base level for a skill in the current game. A zero maxlvl in Skills.txt gives a limit of 20.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/game-rule/get-total-max-stack">getTotalMaxStack</a></td><td>Reads the maximum total stack size for an item under the current game rules.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/game-rule/register-town-level">registerTownLevel</a> <span class="d2rl-new">NEW</span></td><td>Registers a level as a town for the game's town checks.</td><td>0.5.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/game-rule/register-town-rule">registerTownRule</a> <span class="d2rl-new">NEW</span></td><td>Registers a callback that can choose the town of an act for a player restart, town portal, Portal Shrine, or preset blue portal.</td><td>0.5.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/game-rule/unregister-town-rule">unregisterTownRule</a> <span class="d2rl-new">NEW</span></td><td>Removes a town rule owned by this plugin. A rule can remove itself from its callback.</td><td>0.5.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/game-rules">The types of D2RLPlugin/game_rules.h</a></p>

