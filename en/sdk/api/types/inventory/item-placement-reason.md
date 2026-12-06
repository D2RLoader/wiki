---
title: Inventory::ItemPlacementReason
description: Identifies why D2RLoader checks the item policy for a custom player page.
published: true
date: '2026-12-06T23:08:47.166Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:47.166Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Unknown</span></td><td>0</td><td>No placement reason is specified. D2RLoader does not pass this value to the callback.</td></tr>
<tr><td><span class="d2rl-type">LocalMove</span></td><td>1</td><td>A new placement, including a client preview, a move into the page, or creation of an item in the page.</td></tr>
<tr><td><span class="d2rl-type">SavedItemRestore</span></td><td>2</td><td>Reserved for a check during saved item recovery. The current restore path does not call the policy.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/inventory/item-policy-request">Inventory::ItemPolicyRequest</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/inventory">All types of D2RLPlugin/inventory.h</a></p>

