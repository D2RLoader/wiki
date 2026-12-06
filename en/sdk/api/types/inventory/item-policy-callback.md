---
title: Inventory::ItemPolicyCallback
description: Decides whether a custom player page accepts an item.
published: true
date: '2026-12-06T23:08:47.303Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:47.303Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/inventory/item-policy-decision">ItemPolicyDecision</a> Inventory::ItemPolicyCallback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/inventory/item-policy-request">const ItemPolicyRequest*</a> request, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Called on the UI or game thread</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<p>D2RLoader calls this function synchronously during host placement or client preview. An Unknown decision or any unrecognized value blocks placement as a callback fault.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the page.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/item-policy-request">const ItemPolicyRequest*</a> request<br>The proposed placement and the item's matching type codes. This pointer cannot be null.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer the plugin supplied in PlayerPageItemPolicy. It may be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/item-policy-decision">ItemPolicyDecision</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Allow</span></td><td>Continue with the other placement checks.</td></tr>
<tr><td><span class="d2rl-type">Reject</span></td><td>Block the new placement.</td></tr>
<tr><td><span class="d2rl-type">RemoveOnly</span></td><td>Block the new placement, as for Reject. The current save restore path does not call this function.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/inventory/player-page-item-policy">Inventory::PlayerPageItemPolicy</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/inventory">All types of D2RLPlugin/inventory.h</a></p>

