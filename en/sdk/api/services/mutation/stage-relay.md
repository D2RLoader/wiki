---
title: MutationService.stageRelay
description: >-
  Reserves a 16-byte slot in the .relays section of D2R.exe and returns its RVA
  at once. The slot jumps to the requested target after commit writes it.
published: true
date: '2026-12-07T00:59:46.612Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:13.223Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/mutations/result">Result</a> stageRelay( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/mutations">TransactionHandle</a> transaction, <a class="d2rl-type" href="/en/sdk/api/types/mutations/relay-request">const RelayRequest*</a> request, <a class="d2rl-type" href="/en/sdk/api/types/mutations">OperationHandle*</a> operation, <span class="d2rl-type">uint64_t*</span> relayRva )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>API v0.5.0</span><span>D2RLPlugin/mutations.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasMutationServiceField(service, MutationServiceStageRelayFieldEnd)</code> is true.</p>

<p>Use the returned RVA as the target of a relative patch in the same transaction. Commit writes the slot before the patches that use it. Only a relay operation can write inside the relay section.</p>

<p>Each load of a plugin can use up to 256 slots. A slot that D2RLoader starts writing keeps its bytes after rollback or unload. D2RLoader never reuses it in the same process. It counts toward the limit until the next load.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/mutations">TransactionHandle</a> transaction<br>A transaction handle from beginTransaction.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/mutations/relay-request">const RelayRequest*</a> request<br>The relay request. Set structSize to RelayRequestSize and target to an address in committed executable memory.</div></div>
<div><span class="d2rl-n">4</span><div><a class="d2rl-type" href="/en/sdk/api/types/mutations">OperationHandle*</a> operation<br>A writable pointer that receives the staged operation handle.</div></div>
<div><span class="d2rl-n">5</span><div><span class="d2rl-type">uint64_t*</span> relayRva<br>A writable pointer that receives the slot's byte offset from the base of D2R.exe.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/mutations/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>operation has the staged operation handle and relayRva has the slot's RVA.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The relay pool is not available.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context, request, operation, or relayRva is null, structSize is too small, flags is not zero, target is not in committed executable memory, or D2RLoader could not initialize an output.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The transaction does not exist or belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">InvalidState</span></td><td>The transaction no longer accepts staged operations.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not acquire access for a loading or active plugin from context.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader could not read the request or write the final operation handle or relay RVA.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The plugin reached its relay limit, the pool has no free slot, or a C++ exception occurred.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/mutation">All functions of MutationService</a></p>

