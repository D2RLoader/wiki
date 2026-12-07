---
title: DiagnosticsService
description: The 3 functions of DiagnosticsService, declared in D2RLPlugin/diagnostics.h.
published: true
date: '2026-12-07T01:37:11.946Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:01.872Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/diagnostics">Types of diagnostics.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/diagnostics/result">Result</a> DiagnosticsService.<a href="/en/sdk/api/services/diagnostics/enumerate-modification-ranges">enumerateModificationRanges</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/diagnostics/hook-query">const HookQuery*</a> query, <a class="d2rl-type" href="/en/sdk/api/types/diagnostics/modification-range">ModificationRange*</a> ranges, <span class="d2rl-type">uint32_t</span> capacity, <span class="d2rl-type">uint32_t*</span> count ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Lists the exact byte ranges that differ from the expected bytes at a game RVA.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/diagnostics/result">Result</a> DiagnosticsService.<a href="/en/sdk/api/services/diagnostics/enumerate-tracked-modifications">enumerateTrackedModifications</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/diagnostics/modification-range">ModificationRange*</a> entries, <span class="d2rl-type">uint32_t</span> capacity, <span class="d2rl-type">uint32_t*</span> count ) <span class="d2rl-flag">v0.5.0</span> <span class="d2rl-flag d2rl-new">NEW</span></div>
<p>Lists all plugin patches and inline hooks that D2RLoader currently tracks.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/diagnostics/result">Result</a> DiagnosticsService.<a href="/en/sdk/api/services/diagnostics/query-hook-status">queryHookStatus</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/diagnostics/hook-query">const HookQuery*</a> query, <a class="d2rl-type" href="/en/sdk/api/types/diagnostics/hook-status">HookStatus*</a> status ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Compares live bytes at a game RVA with the expected bytes and reports the status of the whole range.</p>
</div>

