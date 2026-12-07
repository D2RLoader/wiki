---
title: StatService
description: The 5 functions of StatService, declared in D2RLPlugin/stats.h.
published: true
date: '2026-12-07T01:37:28.944Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:22.056Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/stats">Types of stats.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/stats/result">Result</a> StatService.<a href="/en/sdk/api/services/stat/read-unit-stat">readUnitStat</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">void*</span> unit, <span class="d2rl-type">uint32_t</span> statId, <span class="d2rl-type">uint32_t</span> layer, <a class="d2rl-type" href="/en/sdk/api/types/stats/value-kind">ValueKind</a> kind, <span class="d2rl-type">int32_t*</span> value ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Reads one stat layer from a game unit, including a client copy.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/stats/result">Result</a> StatService.<a href="/en/sdk/api/services/stat/refresh-unit-stat">refreshUnitStat</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">void*</span> unit, <span class="d2rl-type">uint32_t</span> statId ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Recalculates all layers of one stat on a player or monster, including a client copy.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/stats/result">Result</a> StatService.<a href="/en/sdk/api/services/stat/register-stat-rule">registerStatRule</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/stats/stat-rule">const StatRule*</a> rule, <a class="d2rl-type" href="/en/sdk/api/types/stats">RuleHandle*</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Registers a rule that changes the effective value of one stat for players or monsters. A rule does not change the base value or the saved character.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/stats/result">Result</a> StatService.<a href="/en/sdk/api/services/stat/set-unit-stat">setUnitStat</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">void*</span> unit, <span class="d2rl-type">uint32_t</span> statId, <span class="d2rl-type">uint32_t</span> layer, <span class="d2rl-type">int32_t</span> value ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Sets the base value of one stat layer on a server unit.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/stats/result">Result</a> StatService.<a href="/en/sdk/api/services/stat/unregister-stat-rule">unregisterStatRule</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/stats">RuleHandle</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Removes a stat rule. The game uses the remaining rules the next time it calculates the stat.</p>
</div>

