---
title: MutationService.getInlineHookOriginal
description: >-
  Gets the pointer that calls the original code for an inline hook. It is
  available only after commit succeeds.
published: true
date: '2026-12-06T23:08:12.669Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:12.669Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/mutations/result">Result</a> getInlineHookOriginal( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/mutations">TransactionHandle</a> transaction, <a class="d2rl-type" href="/en/sdk/api/types/mutations">OperationHandle</a> operation, <span class="d2rl-type">void**</span> original )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/mutations.h</span></div>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/mutations">TransactionHandle</a> transaction<br>The handle of the committed transaction.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/mutations">OperationHandle</a> operation<br>The handle from stageInlineHook for this transaction.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">void**</span> original<br>A writable pointer that receives the pointer to call the original code.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/mutations/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>original has the pointer to call the original code.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The transaction does not exist or belongs to a different plugin, or operation is not an inline hook in this transaction.</td></tr>
<tr><td><span class="d2rl-type">InvalidState</span></td><td>The transaction did not commit successfully.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or original is null, or D2RLoader could not initialize original to null.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not acquire access for a loading or active plugin from context.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader could not write the original pointer after it initialized original.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader caught a C++ exception while it retrieved the pointer.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/mutation">All functions of MutationService</a></p>

