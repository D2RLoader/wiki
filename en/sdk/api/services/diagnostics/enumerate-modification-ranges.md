---
title: DiagnosticsService.enumerateModificationRanges
description: Lists the exact byte ranges that differ from the expected bytes at a game RVA.
published: true
date: '2026-12-07T01:37:12.065Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:02.013Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/diagnostics/result">Result</a> enumerateModificationRanges( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/diagnostics/hook-query">const HookQuery*</a> query, <a class="d2rl-type" href="/en/sdk/api/types/diagnostics/modification-range">ModificationRange*</a> ranges, <span class="d2rl-type">uint32_t</span> capacity, <span class="d2rl-type">uint32_t*</span> count )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>API v0.3.0</span><span>D2RLPlugin/diagnostics.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasDiagnosticsServiceField(service, DiagnosticsServiceEnumerateModificationRangesFieldEnd)</code> is true.</p>

<p>Each tracked entry covers the changed bytes that overlap one known plugin patch or hook. Entries can overlap. Untracked entries cover changed bytes with no known owner. Entries are sorted by RVA, then size, then plugin ID. For an inline hook, callThrough is Yes if its recorded call-through address is executable, and No otherwise. Byte patches and untracked changes report Unknown. An executable address alone does not prove a call is safe.</p>

<p>To get the required count, pass null for ranges and zero for capacity. If the count grows between calls, use the new count from BufferTooSmall to resize the array and try again.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/diagnostics/hook-query">const HookQuery*</a> query<br>The game RVA and expected bytes. It must not be null. Set structSize to HookQuerySize. Set flags and reserved to zero. expected must point to expectedSize bytes. expectedSize must be 1 to 65,536 bytes.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/diagnostics/modification-range">ModificationRange*</a> ranges<br>Receives the entries. Pass null to get only the count.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">uint32_t</span> capacity<br>The number of entries that fit in ranges. Use zero for a count-only call.</div></div>
<div><span class="d2rl-n">5</span><div><span class="d2rl-type">uint32_t*</span> count<br>Receives the number of entries on Success or BufferTooSmall. It must not be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/diagnostics/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>All entries were written, or there were no differences.</td></tr>
<tr><td><span class="d2rl-type">BufferTooSmall</span></td><td>There are more entries than capacity, or the count-only call found entries. D2RLoader writes the required count and no entries.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not resolve the range, read the live bytes, or prepare or count the entries.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context, query, count, or expected is null. query.structSize is too small, flags or reserved is not zero, or expectedSize is outside 1 to 65,536 bytes. This also applies when entries exist, ranges is null, and capacity is not zero.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not take a lease for a plugin that is loading or active.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault while reading query or expected, writing count or ranges, or otherwise processing the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/diagnostics">All functions of DiagnosticsService</a></p>

