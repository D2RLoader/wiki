---
title: MutationService.commit
description: >-
  Validates and applies all staged operations in a transaction. A transaction
  can enter commit only once.
published: true
date: '2026-12-06T23:08:12.529Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:12.529Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/mutations/result">Result</a> commit( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/mutations">TransactionHandle</a> transaction, <a class="d2rl-type" href="/en/sdk/api/types/mutations/commit-result">CommitResult*</a> result )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/mutations.h</span></div>

<p>While the plugin loads, a commit with a staged inline hook must come from the thread that loads the plugin. A call from a different thread returns Unsupported in this case.</p>

<p>Check both the return value and the CommitResult. If an operation fails during application, D2RLoader tries to restore the changes. Rollback can fail. A relay slot keeps its bytes after rollback once D2RLoader starts writing it. Cancel the failed transaction to release it and retry any cleanup that is still necessary.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/mutations">TransactionHandle</a> transaction<br>A transaction handle from beginTransaction.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/mutations/commit-result">CommitResult*</a> result<br>A writable pointer that receives the outcome and, when available, the failure reason and operation handle. Set structSize to CommitResultSize before the call.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/mutations/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The transaction committed and all staged operations are active.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>An operation overlaps another operation in this transaction, a committed or partially restored transaction, or an existing tracked modification.</td></tr>
<tr><td><span class="d2rl-type">ExpectedBytesMismatch</span></td><td>The bytes at an operation's address do not match its expected bytes.</td></tr>
<tr><td><span class="d2rl-type">CommitFailed</span></td><td>Hook preparation, a memory write, hook activation, or change tracking failed. The rollback succeeded.</td></tr>
<tr><td><span class="d2rl-type">RollbackFailed</span></td><td>D2RLoader could not restore the changes after a commit failure.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The transaction has an inline hook and the plugin did not declare PluginFlags::NativeHooks, or the transaction has an inline hook and the call came from a different thread while the plugin loads.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or result is null, structSize is too small, an address is outside D2R.exe, a patch violates the relay slot rules, or a relative target is out of reach.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The transaction does not exist or belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">InvalidState</span></td><td>The transaction is empty or is no longer in the staging state.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not acquire access for a loading or active plugin from context.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader could not read or write the result. If application succeeded, it attempts to undo it.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not read the current bytes or caught a C++ exception during commit.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/mutation">All functions of MutationService</a></p>

