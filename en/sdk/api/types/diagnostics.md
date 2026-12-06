---
title: Types of diagnostics.h
description: 'The types of D2RLPlugin/diagnostics.h: 3 structs, 4 enums, 1 handle.'
published: true
date: '2026-12-06T23:08:38.347Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:38.347Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/diagnostics/hook-query">Diagnostics::HookQuery</a></td><td>Selects the game bytes to compare. The calling plugin supplies the address and the expected bytes.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/diagnostics/hook-status">Diagnostics::HookStatus</a></td><td>Holds the comparison result for a whole HookQuery range. D2RLoader fills it after the plugin sets structSize.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/diagnostics/modification-range">Diagnostics::ModificationRange</a></td><td>Describes one entry that D2RLoader writes when it lists changed ranges or tracked modifications.</td><td>0.3.0</td></tr>
</tbody></table>

<h2>Enums</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/diagnostics/call-through-state">Diagnostics::CallThroughState</a></td><td>Reports whether the address that a recorded inline hook uses to call the original code is in executable memory.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/diagnostics/modification-kind">Diagnostics::ModificationKind</a></td><td>Identifies the kind of plugin change that D2RLoader records for a range.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/diagnostics/modification-state">Diagnostics::ModificationState</a></td><td>Describes how a byte range relates to the expected bytes and to D2RLoader's records of plugin changes.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/diagnostics/result">Diagnostics::Result</a></td><td>Reports the result of a DiagnosticsService operation.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Handles</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Ranges</span> = <span class="d2rl-type">std::array&lt;Diagnostics::ModificationRange, Diagnostics::CallThroughCheckCapacity&gt;</span> <span class="d2rl-new">NEW</span></td><td>The fixed-size array that CheckExpectedBytesOrCallThrough uses to receive up to CallThroughCheckCapacity entries.</td><td>0.5.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

