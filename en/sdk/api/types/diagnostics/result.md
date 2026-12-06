---
title: Diagnostics::Result
description: Reports the result of a DiagnosticsService operation.
published: true
date: '2026-12-06T23:08:39.392Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:39.392Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/diagnostics.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>D2RLoader wrote the comparison status or completed the enumeration. The enumeration can have no entries.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>A required argument is missing or a query, output size, or array capacity failed validation.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>2</td><td>D2RLoader could not read the live bytes or prepare the comparison or enumeration result.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>3</td><td>D2RLoader could not obtain access to a loading or active plugin.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>4</td><td>D2RLoader caught a fault during the call, for example while reading expected bytes or writing output.</td></tr>
<tr><td><span class="d2rl-type">BufferTooSmall</span></td><td>5</td><td>The output array cannot hold all entries, or a count-only call found entries. D2RLoader writes the required count but no entries. <span class="d2rl-since">Since SDK 0.3.0</span></td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/diagnostics/enumerate-modification-ranges">DiagnosticsService.enumerateModificationRanges</a></li>
<li><a href="/en/sdk/api/services/diagnostics/enumerate-tracked-modifications">DiagnosticsService.enumerateTrackedModifications</a></li>
<li><a href="/en/sdk/api/services/diagnostics/query-hook-status">DiagnosticsService.queryHookStatus</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/diagnostics">All types of D2RLPlugin/diagnostics.h</a></p>

