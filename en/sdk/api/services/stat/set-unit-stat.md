---
title: StatService.setUnitStat
description: Sets the base value of one stat layer on a server unit.
published: true
date: '2026-12-06T23:08:22.609Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:22.609Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/stats/result">Result</a> setUnitStat( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">void*</span> unit, <span class="d2rl-type">uint32_t</span> statId, <span class="d2rl-type">uint32_t</span> layer, <span class="d2rl-type">int32_t</span> value )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Game thread</span><span>Any time</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/stats.h</span></div>

<p>The game updates the effective value and its dependent stats as it does for its own writes. Normal game rules apply to sending the change to clients and saving it with a character.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It cannot be null.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">void*</span> unit<br>A valid D2R Unit pointer for a server unit.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">uint32_t</span> statId<br>The ItemStatCost.txt row number, from 0 to 32,767.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">uint32_t</span> layer<br>The layer, for example a skill ID for a skill stat. Use 0 for most stats.</div></div>
<div><span class="d2rl-n">5</span><div><span class="d2rl-type">int32_t</span> value<br>The new base value in the game's units. For life, 256 is one hit point.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/stats/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The write changed the base value.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The unit is a client copy or has no stat list, a game guard blocks the decrease, or the requested value would not change the base value.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The call came from a stat rule or outside the server game thread. This result also applies if the write threw an exception.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or unit is null, or statId is above 32,767.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader does not recognize the plugin, or it is neither loading nor active.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/stat">All functions of StatService</a></p>

