---
title: Diagnostics::ModificationRange
description: >-
  Describes one entry that D2RLoader writes when it lists changed ranges or
  tracked modifications.
published: true
date: '2026-12-06T23:08:39.084Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:39.084Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/diagnostics.h</span></div>

<p>In a comparison, a tracked entry covers the changed bytes that overlap one recorded patch or hook. An untracked entry covers changed bytes with no recorded owner. In the tracked list, each entry covers a whole recorded change.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. D2RLoader sets it to ModificationRangeSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Flags for this range. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">rva</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The first byte of the entry, as a byte offset from the game module base.</td></tr>
<tr><td><span class="d2rl-name">size</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of bytes that this entry covers.</td></tr>
<tr><td><span class="d2rl-name">state</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/diagnostics/modification-state">ModificationState</a></td><td>Whether this entry covers a recorded plugin change or changed bytes with no record.</td></tr>
<tr><td><span class="d2rl-name">kind</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/diagnostics/modification-kind">ModificationKind</a></td><td>BytePatch or InlineHook for a tracked entry, or Unknown for an untracked entry.</td></tr>
<tr><td><span class="d2rl-name">callThrough</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/diagnostics/call-through-state">CallThroughState</a></td><td>For an inline hook, whether its recorded address for calling the original code is in executable memory. It is Unknown for byte patches and untracked entries.</td></tr>
<tr><td><span class="d2rl-name">ownerPluginId</span></td><td><span class="d2rl-type">char[64]</span></td><td>The null-terminated plugin ID for a tracked change, or an empty string for an untracked entry.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/diagnostics/enumerate-modification-ranges">DiagnosticsService.enumerateModificationRanges</a></li>
<li><a href="/en/sdk/api/services/diagnostics/enumerate-tracked-modifications">DiagnosticsService.enumerateTrackedModifications</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/diagnostics">All types of D2RLPlugin/diagnostics.h</a></p>

