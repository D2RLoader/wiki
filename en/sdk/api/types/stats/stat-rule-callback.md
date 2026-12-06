---
title: Stats::StatRuleCallback
description: >-
  Lets a plugin change the proposed effective value of a stat during its
  calculation.
published: true
date: '2026-12-06T23:09:19.193Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:19.193Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> Stats::StatRuleCallback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/stats/stat-rule-event">StatRuleEvent*</a> event, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Called on the owning thread</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/stats.h</span></div>

<p>D2RLoader calls it on the thread that calculates the stat, which is the thread that owns the unit. For a unit of the host, that is the game thread. D2RLoader calls higher-priority rules first and calls equal-priority rules in registration order. D2RLoader ignores edits from a callback that faults. A calculation inside a rule skips plugin stat rules. Use only the event and readUnitStat to determine the result. Do not change stats or start game actions here.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the rule.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/stats/stat-rule-event">StatRuleEvent*</a> event<br>The current calculation. Set its value field to change the result. It is valid only during this call.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer supplied with the rule. It may be null.</div></div>
</div>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/stats/stat-rule">Stats::StatRule</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/stats">All types of D2RLPlugin/stats.h</a></p>

