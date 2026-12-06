---
title: MutationService.stageInlineHook
description: >-
  Stages an inline hook. It copies the request and expected bytes without
  changing game memory.
published: true
date: '2026-12-06T23:08:12.948Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:12.948Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/mutations/result">Result</a> stageInlineHook( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/mutations">TransactionHandle</a> transaction, <a class="d2rl-type" href="/en/sdk/api/types/mutations/inline-hook-request">const InlineHookRequest*</a> request, <a class="d2rl-type" href="/en/sdk/api/types/mutations">OperationHandle*</a> operation )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/mutations.h</span></div>

<p>While the plugin loads, this call must come from the thread that loads the plugin. A call from a different thread returns Unsupported. After commit succeeds, use getInlineHookOriginal to get a pointer that calls the original code.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. The plugin must declare PluginFlags::NativeHooks.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/mutations">TransactionHandle</a> transaction<br>A transaction handle from beginTransaction.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/mutations/inline-hook-request">const InlineHookRequest*</a> request<br>The hook request. Set structSize to InlineHookRequestSize. Supply 5 bytes through 1 MiB of expected bytes and a non-null pointer to the hook function.</div></div>
<div><span class="d2rl-n">4</span><div><a class="d2rl-type" href="/en/sdk/api/types/mutations">OperationHandle*</a> operation<br>A writable pointer that receives the staged operation handle.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/mutations/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The hook is staged and operation has its handle.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>flags, reserved, or reserved2 is not zero, the plugin did not declare PluginFlags::NativeHooks, or the call came from a different thread while the plugin loads.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context, request, operation, expected, or target is null, structSize is too small, the size is outside the allowed range, or D2RLoader could not initialize operation.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The transaction does not exist or belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">InvalidState</span></td><td>The transaction no longer accepts staged operations.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not acquire access for a loading or active plugin from context.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader could not read the request or expected bytes, or could not write the new handle.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader caught a C++ exception while it staged the hook.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/mutation">All functions of MutationService</a></p>

