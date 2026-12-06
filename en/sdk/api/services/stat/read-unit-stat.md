---
title: StatService.readUnitStat
description: Reads one stat layer from a game unit, including a client copy.
published: true
date: '2026-12-06T23:08:22.187Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:22.187Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/stats/result">Result</a> readUnitStat( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">void*</span> unit, <span class="d2rl-type">uint32_t</span> statId, <span class="d2rl-type">uint32_t</span> layer, <a class="d2rl-type" href="/en/sdk/api/types/stats/value-kind">ValueKind</a> kind, <span class="d2rl-type">int32_t*</span> value )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Owning thread</span><span>Any time</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/stats.h</span></div>

<p>Base and Effective read the stored values without starting a calculation. A rule can read them in its callback. Native reads the game's result without applying the rules of that stat. It uses the effective value when no rule for the stat is active. When it calculates a value, it does not store it. The calculation can apply rules of other stats outside a stat rule callback. Native applies the game's read minimum, so it can differ from nativeValue. Call it on the thread that owns the unit. For a server unit, that is the game thread. D2RLoader does not check the calling thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It cannot be null.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">void*</span> unit<br>A valid D2R Unit pointer. A rule can use its event's ownerUnit until the callback returns.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">uint32_t</span> statId<br>The ItemStatCost.txt row number, from 0 to 32,767.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">uint32_t</span> layer<br>The layer, for example a skill ID for a skill stat. Use 0 for most stats.</div></div>
<div><span class="d2rl-n">5</span><div><a class="d2rl-type" href="/en/sdk/api/types/stats/value-kind">ValueKind</a> kind<br>Selects the base, effective, or native value.</div></div>
<div><span class="d2rl-n">6</span><div><span class="d2rl-type">int32_t*</span> value<br>Receives the stat value in the game's units. It cannot be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/stats/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>value has the stat value. It is zero if the unit has no stat list or the stat has no table row. A read of a stored value also gives zero if the layer has no entry.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>kind is not Base, Effective, or Native.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context, unit, or value is null, or statId is above 32,767.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader does not recognize the plugin, or it is neither loading nor active.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault while reading the stat or writing value.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/stat">All functions of StatService</a></p>

