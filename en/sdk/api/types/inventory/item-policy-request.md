---
title: Inventory::ItemPolicyRequest
description: >-
  Describes a placement to ItemPolicyCallback. D2RLoader supplies the request
  and its array as copied data.
published: true
date: '2026-12-06T23:08:47.609Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:47.609Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<p>Both are valid only until the synchronous callback returns.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The request size in bytes. D2RLoader sets it to ItemPolicyRequestSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Placement request flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">page</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/inventory">PageRegistrationHandle</a></td><td>The registration handle of the page that would receive the item.</td></tr>
<tr><td><span class="d2rl-name">reason</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/inventory/item-placement-reason">ItemPlacementReason</a></td><td>The reason D2RLoader is checking placement. The current callers use LocalMove.</td></tr>
<tr><td><span class="d2rl-name">matchingItemTypeCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of codes in matchingItemTypes. This count can be zero.</td></tr>
<tr><td><span class="d2rl-name">matchingItemTypes</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/inventory/item-type-four-cc">const ItemTypeFourCC*</a></td><td>The item's exact type and the parent types that D2 considers it to match, in no guaranteed order. This pointer is null when matchingItemTypeCount is zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/inventory/item-policy-callback">Inventory::ItemPolicyCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/inventory">All types of D2RLPlugin/inventory.h</a></p>

