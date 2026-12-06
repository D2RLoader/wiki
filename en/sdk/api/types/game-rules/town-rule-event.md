---
title: GameRules::TownRuleEvent
description: Describes a town choice that D2RLoader gives to a rule callback for one act.
published: true
date: '2026-12-06T23:08:42.643Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:42.643Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.5.0</span><span>D2RLPlugin/game_rules.h</span></div>

<p>The choice applies to a restart, a town portal, a Portal Shrine, or a preset blue portal. The event and game pointer are valid only during the callback. D2RLoader uses only changes to town.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. D2RLoader sets it to TownRuleEventSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Event flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">game</span></td><td><span class="d2rl-type">void*</span></td><td>The game Game object for the arrival. This pointer is valid only during the callback.</td></tr>
<tr><td><span class="d2rl-name">player</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a></td><td>The arrival player's handle for this plugin. It is InvalidPlayerHandle for a preset blue portal or when D2RLoader cannot supply a handle.</td></tr>
<tr><td><span class="d2rl-name">sourceLevelId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The Levels.txt ID of the player's current level, or of the portal object's level for a preset blue portal.</td></tr>
<tr><td><span class="d2rl-name">act</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's index of the act whose town is being chosen, from 0 to 4.</td></tr>
<tr><td><span class="d2rl-name">defaultTown</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The town level ID from ActInfo.txt that the game uses for this act without plugin rules.</td></tr>
<tr><td><span class="d2rl-name">town</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The current destination level ID. The first rule receives defaultTown. Later rules receive the last result. Use defaultTown or a stock or registered town with a Levels.txt row for this act. An invalid choice resets the destination to defaultTown. D2RLoader logs at most one warning per registered rule.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/game-rules/town-rule-callback">GameRules::TownRuleCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/game-rules">All types of D2RLPlugin/game_rules.h</a></p>

