---
title: Diagnostics::HookStatus
description: >-
  Holds the comparison result for a whole HookQuery range. D2RLoader fills it
  after the plugin sets structSize.
published: true
date: '2026-12-06T23:08:38.810Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:38.810Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/diagnostics.h</span></div>

<p>queryHookStatus compares expectedSize live bytes at the query's rva with expected. If any byte differs, the range is Tracked when a recorded plugin patch or inline hook overlaps any part of it. Otherwise it is Untracked.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to HookStatusSize before calling queryHookStatus.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Status flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">state</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/diagnostics/modification-state">ModificationState</a></td><td>The comparison state for the whole query, including bytes with no differences.</td></tr>
<tr><td><span class="d2rl-name">kind</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/diagnostics/modification-kind">ModificationKind</a></td><td>The kinds of recorded changes that overlap a changed range. It is Unknown for Unchanged or Untracked ranges.</td></tr>
<tr><td><span class="d2rl-name">rva</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The starting byte offset from the game module base, copied from the query.</td></tr>
<tr><td><span class="d2rl-name">size</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of bytes compared, copied from expectedSize in the query.</td></tr>
<tr><td><span class="d2rl-name">ownerCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>For a tracked range, the number of distinct plugin IDs with a recorded change that overlaps the query. It is zero for an unchanged or untracked range.</td></tr>
<tr><td><span class="d2rl-name">ownerPluginId</span></td><td><span class="d2rl-type">char[64]</span></td><td>The null-terminated plugin ID if ownerCount is one. Otherwise this is an empty string.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/diagnostics/query-hook-status">DiagnosticsService.queryHookStatus</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/diagnostics">All types of D2RLPlugin/diagnostics.h</a></p>

