---
title: Inventory::ItemPolicyDecision
description: >-
  Tells D2RLoader whether an item can enter a custom player page. The plugin
  returns this value.
published: true
date: '2026-12-06T23:08:47.456Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:47.456Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Unknown</span></td><td>0</td><td>No decision. D2RLoader treats this return value as a callback fault.</td></tr>
<tr><td><span class="d2rl-type">Allow</span></td><td>1</td><td>Permit the placement to continue to the other checks.</td></tr>
<tr><td><span class="d2rl-type">Reject</span></td><td>2</td><td>Deny the placement.</td></tr>
<tr><td><span class="d2rl-type">RemoveOnly</span></td><td>3</td><td>Deny new placement. For saved item recovery, this value denotes keeping the item and permitting only removal.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/inventory/item-policy-callback">Inventory::ItemPolicyCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/inventory">All types of D2RLPlugin/inventory.h</a></p>

