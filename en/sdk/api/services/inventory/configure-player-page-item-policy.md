---
title: InventoryService.configurePlayerPageItemPolicy
description: Sets or clears the callback that decides which items can enter a custom page.
published: true
date: '2026-12-06T23:08:06.206Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:06.206Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> configurePlayerPageItemPolicy( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/inventory/player-page-item-policy">const PlayerPageItemPolicy*</a> policy )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<p>The callback can run for the client placement preview and for host placement. It receives a copy of the item's exact and matching parent type codes. Use ItemPolicyRequestMatchesType to check a code. The request and array are valid only during the callback. Array order is unspecified. Only Allow permits a new placement. Reject and RemoveOnly block it. Invalid decisions fail the check.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/player-page-item-policy">const PlayerPageItemPolicy*</a> policy<br>Non-null policy. Set structSize to PlayerPageItemPolicySize and flags to zero. The loader copies callback and userData. A null callback clears the policy and restores the default allow-all behavior.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The loader set or cleared the callback.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The page is closing.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>flags is not zero.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The registration does not exist.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The registration belongs to a different plugin or load generation.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or policy is null, structSize is too small, or page is InvalidHandle.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The loader could not acquire access to the plugin in its current phase.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>An internal exception prevented the policy change.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>The loader caught a fault while setting the policy, for example while reading policy.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/inventory">All functions of InventoryService</a></p>

