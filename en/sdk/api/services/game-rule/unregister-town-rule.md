---
title: GameRuleService.unregisterTownRule
description: >-
  Removes a town rule owned by this plugin. A rule can remove itself from its
  callback.
published: true
date: '2026-12-07T01:37:13.733Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:04.247Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/game-rules/result">Result</a> unregisterTownRule( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/game-rules">TownRuleHandle</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>API v0.5.0</span><span>D2RLPlugin/game_rules.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasGameRuleServiceField(service, GameRuleServiceUnregisterTownRuleFieldEnd)</code> is true.</p>

<p>A call from outside that rule's callback waits for any running call of the rule to finish. A plugin can also remove a rule when its phase is Faulted or Closing.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/game-rules">TownRuleHandle</a> handle<br>The handle returned by registerTownRule. It must not be zero.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/game-rules/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader removed the rule.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>There is no registered rule with this handle.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>The registered rule belongs to another plugin.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null or handle is zero.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get access to the plugin for cleanup.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>An exception prevented D2RLoader from completing the removal.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/game-rule">All functions of GameRuleService</a></p>

