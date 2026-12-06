---
title: GameRuleService.registerTownRule
description: >-
  Registers a callback that can choose the town of an act for a player restart,
  town portal, Portal Shrine, or preset blue portal.
published: true
date: '2026-12-06T23:08:04.113Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:04.113Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/game-rules/result">Result</a> registerTownRule( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/game-rules/town-rule">const TownRule*</a> rule, <a class="d2rl-type" href="/en/sdk/api/types/game-rules">TownRuleHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.5.0</span><span>D2RLPlugin/game_rules.h</span></div>

<p>A rule registered during load can run after the load succeeds. D2RLoader removes the rule when its plugin unloads. Rules run inline on the game server thread, highest priority first. Equal priorities run in registration order. The game reuses the final town for later queries for the same act during that arrival.</p>

<p>The first rule sees defaultTown. Each later rule sees the town left by the previous rule. Set town to defaultTown, or to a stock or registered town with a Levels.txt row for the act. An invalid choice restores defaultTown and logs one warning for the rule. If a rule faults, D2RLoader logs the fault and ignores the change. Do not start game actions from a rule.</p>

<p>In the event, act is zero-based. sourceLevelId is the player's level, or the portal object's level for a preset blue portal. player is InvalidPlayerHandle for a preset blue portal or if D2RLoader cannot create the handle. game points to the game object and is valid only until the callback returns.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/game-rules/town-rule">const TownRule*</a> rule<br>The rule to copy. It must not be null. Set structSize to TownRuleSize and flags and reserved to zero. The callback must not be null. userData can be null.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/game-rules">TownRuleHandle*</a> handle<br>Receives the rule handle. It must point to writable memory.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/game-rules/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>handle has the registered rule's handle.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>rule has nonzero flags.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>rule or handle is null, structSize is below TownRuleRequiredSize, reserved is nonzero, or callback is null.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>context is null, the plugin is neither loading nor active, or D2RLoader could not get access.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not create or save the registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader could not read rule, could not write to handle, or caught a fault during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/game-rule">All functions of GameRuleService</a></p>

