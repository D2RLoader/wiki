---
title: Types of mutations.h
description: 'The types of D2RLPlugin/mutations.h: 5 structs, 3 enums, 2 handles.'
published: true
date: '2026-12-07T01:02:08.472Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:00.469Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/mutations/byte-patch-request">Mutations::BytePatchRequest</a></td><td>Describes a replacement of game bytes. The plugin fills this structure for stageBytePatch.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/mutations/commit-result">Mutations::CommitResult</a></td><td>Receives the result of commit. The plugin sets structSize, and D2RLoader fills the structure.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/mutations/inline-hook-request">Mutations::InlineHookRequest</a></td><td>Describes an inline hook. The plugin fills this structure for stageInlineHook.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/mutations/rel32-patch-request">Mutations::Rel32PatchRequest</a></td><td>Describes a near relative call or jump. The plugin fills this structure for stageRel32Patch.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/mutations/relay-request">Mutations::RelayRequest</a> <span class="d2rl-new">NEW</span></td><td>Describes an image relay that jumps to an executable address. The plugin fills this structure for stageRelay.</td><td>0.5.0</td></tr>
</tbody></table>

<h2>Enums</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/mutations/commit-flags">Mutations::CommitFlags</a></td><td>Describes whether D2RLoader reports that a failed commit left the original state restored.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/mutations/failure-reason">Mutations::FailureReason</a></td><td>Reports the specific cause of a commit failure when D2RLoader has one.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/mutations/result">Mutations::Result</a></td><td>Reports the outcome of a mutation service call.</td><td>0.3.0</td></tr>
</tbody></table>

<h2>Handles</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Mutations::OperationHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies an operation staged in a transaction. Use it to match a commit failure to a staged operation. For an inline hook, also pass it to getInlineHookOriginal. InvalidOperationHandle identifies no operation.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-type">Mutations::TransactionHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a transaction that D2RLoader created for the plugin through beginTransaction. Use it to stage operations, commit the transaction, or cancel it. InvalidTransactionHandle identifies no transaction.</td><td>0.3.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

