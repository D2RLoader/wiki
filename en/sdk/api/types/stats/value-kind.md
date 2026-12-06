---
title: Stats::ValueKind
description: Selects which value readUnitStat reads for one stat and layer.
published: true
date: '2026-12-06T23:09:19.499Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:19.499Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/stats.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Base</span></td><td>0</td><td>The unit's own value before bonuses from items, states, and stat calculations.</td></tr>
<tr><td><span class="d2rl-type">Effective</span></td><td>1</td><td>The value the game uses after applying bonuses and plugin rules.</td></tr>
<tr><td><span class="d2rl-type">Native</span></td><td>2</td><td>The game's value without applying the plugin rules for this stat. D2RLoader does not store the result of this read. With no active rule for this stat, the read returns Effective. Otherwise it may calculate the value again. This read can apply a minimum that D2RLoader has not yet applied to StatRuleEvent::nativeValue.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/stat/read-unit-stat">StatService.readUnitStat</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/stats">All types of D2RLPlugin/stats.h</a></p>

