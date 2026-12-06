---
title: GameRules::TownRuleCallback
description: >-
  Lets a plugin choose the destination town during arrival processing on the
  game server thread.
published: true
date: '2026-12-06T23:08:42.484Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:42.484Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> GameRules::TownRuleCallback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/game-rules/town-rule-event">TownRuleEvent*</a> event, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Called on the game thread</span><span>D2RLoader</span><span>Since SDK 0.5.0</span><span>D2RLPlugin/game_rules.h</span></div>

<p>D2RLoader runs the rules once per act during an arrival and reuses the choice for that act. Higher priorities run first. Rules with the same priority run in registration order. D2RLoader ignores edits from a callback that faults. Do not start game actions here.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the rule.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/game-rules/town-rule-event">TownRuleEvent*</a> event<br>The town choice. Set its town field to change the destination. It is valid only during this call.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer supplied with the rule. It may be null.</div></div>
</div>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/game-rules/town-rule">GameRules::TownRule</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/game-rules">All types of D2RLPlugin/game_rules.h</a></p>

