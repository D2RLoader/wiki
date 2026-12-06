---
title: Mutations::Result
description: Reports the outcome of a mutation service call.
published: true
date: '2026-12-06T23:09:01.629Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:01.629Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/mutations.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>The requested action completed.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>A required argument is missing, an input fails validation, or an output cannot be initialized.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>2</td><td>The requested feature or options are not available for this call.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>3</td><td>D2RLoader could not obtain access for a loading or active plugin.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>4</td><td>The plugin has no matching transaction, or the requested inline hook is not in that transaction.</td></tr>
<tr><td><span class="d2rl-type">InvalidState</span></td><td>5</td><td>The transaction state prevents this action, or the transaction is empty at commit.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>6</td><td>An operation overlaps another operation in this transaction or a conflicting modification.</td></tr>
<tr><td><span class="d2rl-type">ExpectedBytesMismatch</span></td><td>7</td><td>The current bytes do not match the bytes that the operation expected.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>8</td><td>D2RLoader could not perform the work, for example because it reached a relay limit or could not read game bytes.</td></tr>
<tr><td><span class="d2rl-type">CommitFailed</span></td><td>9</td><td>Commit could not apply the transaction, but rollback succeeded. Read failureReason for the cause.</td></tr>
<tr><td><span class="d2rl-type">RollbackFailed</span></td><td>10</td><td>D2RLoader could not restore all patches and hooks after a commit failure or during a cleanup retry.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>11</td><td>D2RLoader caught a fault when it read input or wrote output.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/mutation/begin-transaction">MutationService.beginTransaction</a></li>
<li><a href="/en/sdk/api/services/mutation/cancel-transaction">MutationService.cancelTransaction</a></li>
<li><a href="/en/sdk/api/services/mutation/commit">MutationService.commit</a></li>
<li><a href="/en/sdk/api/services/mutation/get-inline-hook-original">MutationService.getInlineHookOriginal</a></li>
<li><a href="/en/sdk/api/services/mutation/stage-byte-patch">MutationService.stageBytePatch</a></li>
<li><a href="/en/sdk/api/services/mutation/stage-inline-hook">MutationService.stageInlineHook</a></li>
<li><a href="/en/sdk/api/services/mutation/stage-rel32-patch">MutationService.stageRel32Patch</a></li>
<li><a href="/en/sdk/api/services/mutation/stage-relay">MutationService.stageRelay</a></li>
<li><a href="/en/sdk/api/types/mutations/commit-result">Mutations::CommitResult</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/mutations">All types of D2RLPlugin/mutations.h</a></p>

