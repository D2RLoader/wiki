---
title: MutationService.beginTransaction
description: Starts an empty transaction owned by the calling plugin.
published: true
date: '2026-12-06T23:08:12.213Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:12.213Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/mutations/result">Result</a> beginTransaction( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/mutations">TransactionHandle*</a> transaction )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/mutations.h</span></div>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/mutations">TransactionHandle*</a> transaction<br>A writable pointer that receives the transaction handle.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/mutations/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>transaction has the new handle.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or transaction is null, or D2RLoader could not write InvalidTransactionHandle to transaction.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not acquire access for a loading or active plugin from context.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader could not write the new handle after it initialized transaction.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader caught a C++ exception while it created the transaction.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/mutation">All functions of MutationService</a></p>

