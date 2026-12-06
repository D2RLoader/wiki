---
title: MutationService
description: The 8 functions of MutationService, declared in D2RLPlugin/mutations.h.
published: true
date: '2026-12-06T23:08:12.078Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:12.078Z'
---

<table class="d2rl-functions"><thead><tr><th>Function</th><th>What it does</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/mutation/begin-transaction">beginTransaction</a></td><td>Starts an empty transaction owned by the calling plugin.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/mutation/cancel-transaction">cancelTransaction</a></td><td>Cancels a transaction that did not commit. It retries cleanup if an earlier rollback failed.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/mutation/commit">commit</a></td><td>Validates and applies all staged operations in a transaction. A transaction can enter commit only once.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/mutation/get-inline-hook-original">getInlineHookOriginal</a></td><td>Gets the pointer that calls the original code for an inline hook. It is available only after commit succeeds.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/mutation/stage-byte-patch">stageBytePatch</a></td><td>Stages a byte patch. It copies the request and both byte arrays without changing game memory.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/mutation/stage-inline-hook">stageInlineHook</a></td><td>Stages an inline hook. It copies the request and expected bytes without changing game memory.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/mutation/stage-rel32-patch">stageRel32Patch</a></td><td>Stages a near relative call or jump. It copies the request and expected bytes without changing game memory.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/mutation/stage-relay">stageRelay</a> <span class="d2rl-new">NEW</span></td><td>Reserves a 16-byte slot in the .relays section of D2R.exe and returns its RVA at once. The slot jumps to the requested target after commit writes it.</td><td>0.5.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/mutations">The types of D2RLPlugin/mutations.h</a></p>

