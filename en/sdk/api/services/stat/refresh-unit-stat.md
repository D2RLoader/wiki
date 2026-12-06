---
title: StatService.refreshUnitStat
description: >-
  Recalculates all layers of one stat on a player or monster, including a client
  copy.
published: true
date: '2026-12-06T23:08:22.342Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:22.342Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/stats/result">Result</a> refreshUnitStat( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">void*</span> unit, <span class="d2rl-type">uint32_t</span> statId )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Owning thread</span><span>Any time</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/stats.h</span></div>

<p>Use this when a condition that is not a stat changes, for example a state or an area. Call it on the thread that owns the unit. For a server unit, that is the game thread. D2RLoader does not check the thread, but it refuses calls from a rule.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It cannot be null.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">void*</span> unit<br>A valid D2R Unit pointer for a player or monster.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">uint32_t</span> statId<br>The ItemStatCost.txt row number, from 0 to 32,767.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/stats/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader recalculated the stat or made no change because the stat has no table row.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>unit is not a player or monster, or has no extended stat list.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The call came from a stat rule, or D2RLoader caught an exception during the calculation.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or unit is null, or statId is above 32,767.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader does not recognize the plugin, or it is neither loading nor active.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/stat">All functions of StatService</a></p>

