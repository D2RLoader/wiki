---
title: Mutations::FailureReason
description: Reports the specific cause of a commit failure when D2RLoader has one.
published: true
date: '2026-12-06T23:09:01.074Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:01.074Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/mutations.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">None</span></td><td>0</td><td>No specific failure reason is available. A successful commit also uses this value.</td></tr>
<tr><td><span class="d2rl-type">EmptyTransaction</span></td><td>1</td><td>The transaction has no staged operations.</td></tr>
<tr><td><span class="d2rl-type">InvalidRange</span></td><td>2</td><td>Commit could not resolve or read a patch range, reach a relative target, or accept the relay range.</td></tr>
<tr><td><span class="d2rl-type">Overlap</span></td><td>3</td><td>A staged range overlaps another staged range or an existing modification that still conflicts.</td></tr>
<tr><td><span class="d2rl-type">ExpectedBytesMismatch</span></td><td>4</td><td>The bytes already at the operation's address differ from its expected bytes.</td></tr>
<tr><td><span class="d2rl-type">NativeHooksRequired</span></td><td>5</td><td>D2RLoader could not obtain native hook access for a transaction with an inline hook.</td></tr>
<tr><td><span class="d2rl-type">HookPreparationFailed</span></td><td>6</td><td>D2RLoader could not initialize inline hooks or create a requested hook.</td></tr>
<tr><td><span class="d2rl-type">MemoryWriteFailed</span></td><td>7</td><td>D2RLoader could not write a patch or relay slot.</td></tr>
<tr><td><span class="d2rl-type">HookEnableFailed</span></td><td>8</td><td>D2RLoader could not schedule or enable the prepared hooks.</td></tr>
<tr><td><span class="d2rl-type">TrackingFailed</span></td><td>9</td><td>D2RLoader could not record an applied operation for diagnostics.</td></tr>
<tr><td><span class="d2rl-type">RollbackFailed</span></td><td>10</td><td>Commit failed and D2RLoader could not remove all hooks or restore all patch bytes.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/mutations/commit-result">Mutations::CommitResult</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/mutations">All types of D2RLPlugin/mutations.h</a></p>

