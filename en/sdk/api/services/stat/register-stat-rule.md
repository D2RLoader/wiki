---
title: StatService.registerStatRule
description: >-
  Registers a rule that changes the effective value of one stat for players or
  monsters. A rule does not change the base value or the saved character.
published: true
date: '2026-12-06T23:08:22.475Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:22.475Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/stats/result">Result</a> registerStatRule( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/stats/stat-rule">const StatRule*</a> rule, <a class="d2rl-type" href="/en/sdk/api/types/stats">RuleHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/stats.h</span></div>

<p>The game stores the result. It calls rules when it calculates the stat, including when a listed dependency changes. Rules run in priority order, highest first, then in registration order. A fault leaves the previous value unchanged. Rules run on the host and on a multiplayer client. Run the plugin on both sides to keep their values consistent. A registration made during load starts after load succeeds. D2RLoader removes the rule when the plugin unloads.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It cannot be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/stats/stat-rule">const StatRule*</a> rule<br>The rule to copy. Set structSize to StatRuleSize and flags to zero. Zero unitMask selects both unit types.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/stats">RuleHandle*</a> handle<br>Receives the rule handle. It cannot be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/stats/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>handle has the new rule handle.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>flags is not zero or unitMask has bits other than RulePlayers and RuleMonsters.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>rule, handle, or rule.callback is null, or structSize is less than StatRuleRequiredSize. A stat ID is above 32,767, dependencyCount is above 8, or a dependency is the stat itself.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>context is null or unknown, or the plugin is neither loading nor active.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not create or store the registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during registration, for example while reading rule or writing handle.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/stat">All functions of StatService</a></p>

