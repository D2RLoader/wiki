---
title: MutationService
description: The 8 functions of MutationService, declared in D2RLPlugin/mutations.h.
published: true
date: '2026-12-07T00:59:43.422Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:12.078Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/mutations">Types of mutations.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/mutations/result">Result</a> MutationService.<a href="/en/sdk/api/services/mutation/begin-transaction">beginTransaction</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/mutations">TransactionHandle*</a> transaction ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Starts an empty transaction owned by the calling plugin.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/mutations/result">Result</a> MutationService.<a href="/en/sdk/api/services/mutation/cancel-transaction">cancelTransaction</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/mutations">TransactionHandle</a> transaction ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Cancels a transaction that did not commit. It retries cleanup if an earlier rollback failed.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/mutations/result">Result</a> MutationService.<a href="/en/sdk/api/services/mutation/commit">commit</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/mutations">TransactionHandle</a> transaction, <a class="d2rl-type" href="/en/sdk/api/types/mutations/commit-result">CommitResult*</a> result ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Validates and applies all staged operations in a transaction. A transaction can enter commit only once.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/mutations/result">Result</a> MutationService.<a href="/en/sdk/api/services/mutation/get-inline-hook-original">getInlineHookOriginal</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/mutations">TransactionHandle</a> transaction, <a class="d2rl-type" href="/en/sdk/api/types/mutations">OperationHandle</a> operation, <span class="d2rl-type">void**</span> original ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Gets the pointer that calls the original code for an inline hook. It is available only after commit succeeds.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/mutations/result">Result</a> MutationService.<a href="/en/sdk/api/services/mutation/stage-byte-patch">stageBytePatch</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/mutations">TransactionHandle</a> transaction, <a class="d2rl-type" href="/en/sdk/api/types/mutations/byte-patch-request">const BytePatchRequest*</a> request, <a class="d2rl-type" href="/en/sdk/api/types/mutations">OperationHandle*</a> operation ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Stages a byte patch. It copies the request and both byte arrays without changing game memory.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/mutations/result">Result</a> MutationService.<a href="/en/sdk/api/services/mutation/stage-inline-hook">stageInlineHook</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/mutations">TransactionHandle</a> transaction, <a class="d2rl-type" href="/en/sdk/api/types/mutations/inline-hook-request">const InlineHookRequest*</a> request, <a class="d2rl-type" href="/en/sdk/api/types/mutations">OperationHandle*</a> operation ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Stages an inline hook. It copies the request and expected bytes without changing game memory.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/mutations/result">Result</a> MutationService.<a href="/en/sdk/api/services/mutation/stage-rel32-patch">stageRel32Patch</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/mutations">TransactionHandle</a> transaction, <a class="d2rl-type" href="/en/sdk/api/types/mutations/rel32-patch-request">const Rel32PatchRequest*</a> request, <a class="d2rl-type" href="/en/sdk/api/types/mutations">OperationHandle*</a> operation ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Stages a near relative call or jump. It copies the request and expected bytes without changing game memory.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/mutations/result">Result</a> MutationService.<a href="/en/sdk/api/services/mutation/stage-relay">stageRelay</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/mutations">TransactionHandle</a> transaction, <a class="d2rl-type" href="/en/sdk/api/types/mutations/relay-request">const RelayRequest*</a> request, <a class="d2rl-type" href="/en/sdk/api/types/mutations">OperationHandle*</a> operation, <span class="d2rl-type">uint64_t*</span> relayRva ) <span class="d2rl-flag">v0.5.0</span> <span class="d2rl-flag d2rl-new">NEW</span></div>
<p>Reserves a 16-byte slot in the .relays section of D2R.exe and returns its RVA at once. The slot jumps to the requested target after commit writes it.</p>
</div>

