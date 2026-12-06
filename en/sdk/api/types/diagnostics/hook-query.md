---
title: Diagnostics::HookQuery
description: >-
  Selects the game bytes to compare. The calling plugin supplies the address and
  the expected bytes.
published: true
date: '2026-12-06T23:08:38.671Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:38.671Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/diagnostics.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to HookQuerySize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Query flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">rva</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The address of the first byte to compare, as a byte offset from the game module base.</td></tr>
<tr><td><span class="d2rl-name">expected</span></td><td><span class="d2rl-type">const void*</span></td><td>The expected bytes for the whole range. Supply a non-null pointer to expectedSize readable bytes.</td></tr>
<tr><td><span class="d2rl-name">expectedSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of bytes to compare. Supply 1 to 65,536 bytes.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. Set this field to zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/diagnostics/enumerate-modification-ranges">DiagnosticsService.enumerateModificationRanges</a></li>
<li><a href="/en/sdk/api/services/diagnostics/query-hook-status">DiagnosticsService.queryHookStatus</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/diagnostics">All types of D2RLPlugin/diagnostics.h</a></p>

