---
title: Diagnostics::ModificationState
description: >-
  Describes how a byte range relates to the expected bytes and to D2RLoader's
  records of plugin changes.
published: true
date: '2026-12-06T23:08:39.235Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:39.235Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/diagnostics.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Unchanged</span></td><td>0</td><td>All compared live bytes match the expected bytes.</td></tr>
<tr><td><span class="d2rl-type">Tracked</span></td><td>1</td><td>In a comparison, a recorded plugin patch or hook overlaps the range. In the tracked list, the range is a record.</td></tr>
<tr><td><span class="d2rl-type">Untracked</span></td><td>2</td><td>Live bytes differ from the expected bytes and no recorded plugin patch or hook overlaps the range.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/diagnostics/hook-status">Diagnostics::HookStatus</a></li>
<li><a href="/en/sdk/api/types/diagnostics/modification-range">Diagnostics::ModificationRange</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/diagnostics">All types of D2RLPlugin/diagnostics.h</a></p>

