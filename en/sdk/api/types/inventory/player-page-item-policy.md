---
title: Inventory::PlayerPageItemPolicy
description: >-
  Sets or clears the item admission policy for one registered page. The plugin
  fills this structure.
published: true
date: '2026-12-06T23:08:49.495Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:49.495Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<p>D2RLoader copies the callback and userData pointers before configurePlayerPageItemPolicy returns.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of the policy description in bytes. Set it to PlayerPageItemPolicySize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Item policy flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">page</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/inventory">PageRegistrationHandle</a></td><td>The registration handle of the page whose policy to change. The page must belong to the calling plugin.</td></tr>
<tr><td><span class="d2rl-name">callback</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/inventory/item-policy-callback">ItemPolicyCallback</a></td><td>Decides whether an item can enter. Set this pointer to null to restore the default policy, which allows all items.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>The pointer D2RLoader passes to callback. It may be null. D2RLoader ignores it if callback is null.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/inventory/configure-player-page-item-policy">InventoryService.configurePlayerPageItemPolicy</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/inventory">All types of D2RLPlugin/inventory.h</a></p>

