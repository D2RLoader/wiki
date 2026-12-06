---
title: Mutations::CommitResult
description: >-
  Receives the result of commit. The plugin sets structSize, and D2RLoader fills
  the structure.
published: true
date: '2026-12-06T23:09:00.928Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:00.928Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/mutations.h</span></div>

<p>Check the return value as well. D2RLoader can fail to read or write the result structure.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to CommitResultSize before calling commit.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/mutations/commit-flags">CommitFlags</a></td><td>Reports whether the original patch and hook state is restored after failure. Success sets flags to None. D2RLoader does not clear bytes once it starts writing a relay slot, even if the commit fails.</td></tr>
<tr><td><span class="d2rl-name">result</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/mutations/result">Result</a></td><td>The outcome that D2RLoader wrote for this commit attempt.</td></tr>
<tr><td><span class="d2rl-name">failureReason</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/mutations/failure-reason">FailureReason</a></td><td>A more specific cause of a failure, or FailureReason::None when no specific cause is available.</td></tr>
<tr><td><span class="d2rl-name">operation</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/mutations">OperationHandle</a></td><td>The handle of the operation associated with the failure, or InvalidOperationHandle if none was identified.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/mutation/commit">MutationService.commit</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/mutations">All types of D2RLPlugin/mutations.h</a></p>

