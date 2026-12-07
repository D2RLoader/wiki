---
title: ItemService.augmentItemAffix
description: >-
  Adds one eligible prefix or suffix to a Magic or Rare item without changing
  its handle, saved identity, or seeds. It can also consume all or part of a
  separate payment item.
published: true
date: '2026-12-07T00:59:33.462Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:08.523Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> augmentItemAffix( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/item/affix-augment-request">const AffixAugmentRequest*</a> request, <a class="d2rl-type" href="/en/sdk/api/types/item/affix-augment-result">AffixAugmentResult*</a> result )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Game thread</span><span>After load</span><span>API v0.3.0</span><span>D2RLPlugin/item.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasItemServiceField(service, ItemServiceAffixAugmentFieldEnd)</code> is true.</p>

<p>Check the AffixAugment capability before the call. Both items must be stored in the player's own inventory or on the cursor. Shared stash is not supported. Leave the payment handle invalid and the payment quantity zero for a free operation. Use zero limits for D2R's limits, or lower limits for a custom rule. RandomEligible requires affixId zero. ExplicitId requires a nonzero combined affix ID and the exact side.</p>

<p>Check result.failure for the reason. RollbackFailed means the state may have changed and D2RLoader blocks more affix changes until the next game session.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/affix-augment-request">const AffixAugmentRequest*</a> request<br>The target, affix selection, limits, and optional payment. Set structSize to AffixAugmentRequestSize.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/affix-augment-result">AffixAugmentResult*</a> result<br>Receives the applied affix and consumed quantity or the failure. Set structSize to AffixAugmentResultSize.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2R applied the affix and consumed any requested payment.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>An affix limit was reached, no requested affix is eligible, or a whole payment item has socket contents.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The target cannot be augmented, or the target or payment is in an unsupported location.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>A required pointer, size, flag, handle, affix selection, ID, limit, or payment is invalid.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call did not come from a game callback.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get an active lease for the plugin.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>Another plugin owns a handle, or the target or payment belongs to a different player.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>A handle no longer identifies the same live player or item in this session.</td></tr>
<tr><td><span class="d2rl-type">NotAuthoritative</span></td><td>The session is not a local game or a TCP/IP host.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not prepare, apply, verify, publish, or safely restore the change, or affix changes are blocked for this session.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call. The result write can fail after the change commits.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/item">All functions of ItemService</a></p>

