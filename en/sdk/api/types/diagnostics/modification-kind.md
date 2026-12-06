---
title: Diagnostics::ModificationKind
description: Identifies the kind of plugin change that D2RLoader records for a range.
published: true
date: '2026-12-06T23:08:38.947Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:38.947Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/diagnostics.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Unknown</span></td><td>0</td><td>D2RLoader reports no recorded change kind for the range.</td></tr>
<tr><td><span class="d2rl-type">BytePatch</span></td><td>1</td><td>The recorded change is a patch to live bytes.</td></tr>
<tr><td><span class="d2rl-type">InlineHook</span></td><td>2</td><td>The recorded change is an inline hook.</td></tr>
<tr><td><span class="d2rl-type">Multiple</span></td><td>3</td><td>Both a recorded byte patch and a recorded inline hook overlap a changed range in HookStatus.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/diagnostics/hook-status">Diagnostics::HookStatus</a></li>
<li><a href="/en/sdk/api/types/diagnostics/modification-range">Diagnostics::ModificationRange</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/diagnostics">All types of D2RLPlugin/diagnostics.h</a></p>

