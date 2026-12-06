---
title: Mutations::CommitFlags
description: >-
  Describes whether D2RLoader reports that a failed commit left the original
  state restored.
published: true
date: '2026-12-06T23:09:00.795Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:00.795Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/mutations.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">None</span></td><td>0</td><td>No restoration flag is set. A successful commit uses this value.</td></tr>
<tr><td><span class="d2rl-type">OriginalStateRestored</span></td><td>1</td><td>No patch or hook from the failed commit remains active. This flag does not mean that relay bytes were cleared.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/mutations/commit-result">Mutations::CommitResult</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/mutations">All types of D2RLPlugin/mutations.h</a></p>

