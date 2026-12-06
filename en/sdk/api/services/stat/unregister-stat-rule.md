---
title: StatService.unregisterStatRule
description: >-
  Removes a stat rule. The game uses the remaining rules the next time it
  calculates the stat.
published: true
date: '2026-12-06T23:08:22.742Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:22.742Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/stats/result">Result</a> unregisterStatRule( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/stats">RuleHandle</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/stats.h</span></div>

<p>A rule can remove itself from its callback. Otherwise, this call waits for running callbacks of that rule to finish.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It cannot be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/stats">RuleHandle</a> handle<br>The handle of a rule that this plugin registered. It cannot be InvalidHandle.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/stats/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader removed the rule.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No registered rule has this handle.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The handle belongs to another plugin.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null or handle is InvalidHandle.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader does not recognize the plugin or its current phase does not permit cleanup.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader caught an exception while removing the rule or waiting for its callbacks.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/stat">All functions of StatService</a></p>

