---
title: GameRuleService
description: The 7 functions of GameRuleService, declared in D2RLPlugin/game_rules.h.
published: true
date: '2026-12-07T00:59:19.001Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:03.227Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/game-rules">Types of game_rules.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/game-rules/result">Result</a> GameRuleService.<a href="/en/sdk/api/services/game-rule/can-allocate-skill">canAllocateSkill</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a> player, <span class="d2rl-type">uint32_t</span> skillId, <span class="d2rl-type">bool*</span> allowed ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Checks whether a player can spend points to raise a skill. It does not spend points.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/game-rules/result">Result</a> GameRuleService.<a href="/en/sdk/api/services/game-rule/get-max-sockets">getMaxSockets</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a> item, <span class="d2rl-type">uint32_t*</span> maximum ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Reads the maximum number of sockets for an item under the current game rules.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/game-rules/result">Result</a> GameRuleService.<a href="/en/sdk/api/services/game-rule/get-runtime-max-skill-level">getRuntimeMaxSkillLevel</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">uint32_t</span> skillId, <span class="d2rl-type">uint32_t*</span> maximum ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Reads the maximum base level for a skill in the current game. A zero maxlvl in Skills.txt gives a limit of 20.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/game-rules/result">Result</a> GameRuleService.<a href="/en/sdk/api/services/game-rule/get-total-max-stack">getTotalMaxStack</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a> item, <span class="d2rl-type">uint32_t*</span> maximum ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Reads the maximum total stack size for an item under the current game rules.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/game-rules/result">Result</a> GameRuleService.<a href="/en/sdk/api/services/game-rule/register-town-level">registerTownLevel</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">uint32_t</span> levelId ) <span class="d2rl-flag">v0.5.0</span> <span class="d2rl-flag d2rl-new">NEW</span></div>
<p>Registers a level as a town for the game's town checks.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/game-rules/result">Result</a> GameRuleService.<a href="/en/sdk/api/services/game-rule/register-town-rule">registerTownRule</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/game-rules/town-rule">const TownRule*</a> rule, <a class="d2rl-type" href="/en/sdk/api/types/game-rules">TownRuleHandle*</a> handle ) <span class="d2rl-flag">v0.5.0</span> <span class="d2rl-flag d2rl-new">NEW</span></div>
<p>Registers a callback that can choose the town of an act for a player restart, town portal, Portal Shrine, or preset blue portal.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/game-rules/result">Result</a> GameRuleService.<a href="/en/sdk/api/services/game-rule/unregister-town-rule">unregisterTownRule</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/game-rules">TownRuleHandle</a> handle ) <span class="d2rl-flag">v0.5.0</span> <span class="d2rl-flag d2rl-new">NEW</span></div>
<p>Removes a town rule owned by this plugin. A rule can remove itself from its callback.</p>
</div>

