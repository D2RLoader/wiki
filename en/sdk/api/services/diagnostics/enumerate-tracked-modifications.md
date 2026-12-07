---
title: DiagnosticsService.enumerateTrackedModifications
description: Lists all plugin patches and inline hooks that D2RLoader currently tracks.
published: true
date: '2026-12-07T00:59:16.608Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:02.190Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/diagnostics/result">Result</a> enumerateTrackedModifications( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/diagnostics/modification-range">ModificationRange*</a> entries, <span class="d2rl-type">uint32_t</span> capacity, <span class="d2rl-type">uint32_t*</span> count )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>API v0.5.0</span><span>D2RLPlugin/diagnostics.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasDiagnosticsServiceField(service, DiagnosticsServiceEnumerateTrackedModificationsFieldEnd)</code> is true.</p>

<p>Each entry is Tracked and gives the full range, kind, and owner. Entries are sorted by RVA, then by registration order for equal RVAs. D2RLoader's own patches and bytes that a DLL writes directly are not in the list. For an inline hook, callThrough is Yes if its recorded call-through address is executable, and No otherwise. Byte patches report Unknown. An executable address alone does not prove a call is safe.</p>

<p>To get the required count, pass null for entries and zero for capacity. If the count grows between calls, use the new count from BufferTooSmall to resize the array and try again.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/diagnostics/modification-range">ModificationRange*</a> entries<br>Receives the tracked entries. Pass null to get only the count.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">uint32_t</span> capacity<br>The number of entries that fit in entries. Use zero for a count-only call.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">uint32_t*</span> count<br>Receives the number of entries on Success or BufferTooSmall. It must not be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/diagnostics/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>All entries were written, or there were no tracked entries.</td></tr>
<tr><td><span class="d2rl-type">BufferTooSmall</span></td><td>There are more entries than capacity, or tracked entries exist and entries is null with zero capacity. No entries are written.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not collect the entries, or their count does not fit in uint32_t.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or count is null. This also applies when tracked entries exist, entries is null, and capacity is not zero.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not take a lease for a plugin that is loading or active.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault, for example when it wrote count or entries.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/diagnostics">All functions of DiagnosticsService</a></p>

