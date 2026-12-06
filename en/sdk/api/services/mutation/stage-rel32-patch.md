---
title: MutationService.stageRel32Patch
description: >-
  Stages a near relative call or jump. It copies the request and expected bytes
  without changing game memory.
published: true
date: '2026-12-06T23:08:13.087Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:13.087Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/mutations/result">Result</a> stageRel32Patch( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/mutations">TransactionHandle</a> transaction, <a class="d2rl-type" href="/en/sdk/api/types/mutations/rel32-patch-request">const Rel32PatchRequest*</a> request, <a class="d2rl-type" href="/en/sdk/api/types/mutations">OperationHandle*</a> operation )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/mutations.h</span></div>

<p>Both RVAs must be inside D2R.exe. Use stageRelay for a destination outside the image. A relay target must start at a slot that this plugin staged in this transaction or wrote in an earlier transaction that is still committed. Commit checks these rules and fills any bytes after the five-byte instruction with NOPs.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/mutations">TransactionHandle</a> transaction<br>A transaction handle from beginTransaction.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/mutations/rel32-patch-request">const Rel32PatchRequest*</a> request<br>The patch request. Set structSize to Rel32PatchRequestSize. Set size to 5 bytes through 1 MiB and make expectedSize match it.</div></div>
<div><span class="d2rl-n">4</span><div><a class="d2rl-type" href="/en/sdk/api/types/mutations">OperationHandle*</a> operation<br>A writable pointer that receives the staged operation handle.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/mutations/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The patch is staged and operation has its handle.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>flags or reserved is not zero.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context, request, operation, or expected is null, structSize is too small, kind is not Call or Jump, the sizes do not match or are outside the allowed range, or D2RLoader could not initialize operation.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The transaction does not exist or belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">InvalidState</span></td><td>The transaction no longer accepts staged operations.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not acquire access for a loading or active plugin from context.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader could not read the request or expected bytes, or could not write the new handle.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader caught a C++ exception while it staged the patch.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/mutation">All functions of MutationService</a></p>

