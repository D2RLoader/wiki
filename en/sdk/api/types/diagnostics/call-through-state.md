---
title: Diagnostics::CallThroughState
description: >-
  Reports whether the address that a recorded inline hook uses to call the
  original code is in executable memory.
published: true
date: '2026-12-06T23:08:38.488Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:38.488Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/diagnostics.h</span></div>

<p>This check does not call the address or prove that a call to it is safe.</p>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Unknown</span></td><td>0</td><td>There is no recorded inline hook to check, such as for a byte patch or an untracked change.</td></tr>
<tr><td><span class="d2rl-type">No</span></td><td>1</td><td>The recorded inline hook has no call-through address or its address fails the executable-memory check.</td></tr>
<tr><td><span class="d2rl-type">Yes</span></td><td>2</td><td>The recorded inline hook has a call-through address that passes the executable-memory check.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/diagnostics/modification-range">Diagnostics::ModificationRange</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/diagnostics">All types of D2RLPlugin/diagnostics.h</a></p>

