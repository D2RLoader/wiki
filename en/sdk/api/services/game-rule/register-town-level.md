---
title: GameRuleService.registerTownLevel
description: Registers a level as a town for the game's town checks.
published: true
date: '2026-12-07T00:59:20.967Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:03.966Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/game-rules/result">Result</a> registerTownLevel( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">uint32_t</span> levelId )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Load only</span><span>API v0.5.0</span><span>D2RLPlugin/game_rules.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasGameRuleServiceField(service, GameRuleServiceRegisterTownLevelFieldEnd)</code> is true.</p>

<p>The level stays a town until all plugins that registered it unload. A town rule can choose the level if it has a Levels.txt row for the act of the arrival.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">uint32_t</span> levelId<br>The level ID, from 1 to 65535 inclusive.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/game-rules/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader accepted the registration. Stock towns 1, 40, 75, 103, and 109 need no change.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null or levelId is outside 1 to 65535.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The plugin is not loading, or D2RLoader could not get access to it or save the registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/game-rule">All functions of GameRuleService</a></p>

