---
title: Items::ExistingItemOperation
description: >-
  Describes one operation that the plugin requests on an existing item. It keeps
  the item's handle and native identity.
published: true
date: '2026-12-06T23:08:51.420Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:51.420Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<p>Debit and Edit accept stored items or items on the cursor. Move accepts items in an inventory, Cube, personal stash, shared stash, or the current custom page. It rejects moves involving equipment, the cursor, the belt, trade, a corpse, or the ground before mutation. Shared stash moves require SharedStashWrite.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to ExistingItemOperationSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Operation flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">kind</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/existing-item-operation-kind">ExistingItemOperationKind</a></td><td>The operation to perform. This value selects the corresponding union field.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">item</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a></td><td>The handle of the item to change. Each handle can appear only once in the transaction.</td></tr>
<tr><td><span class="d2rl-name">debit</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/existing-item-debit">ExistingItemDebit</a></td><td>The amount to subtract when kind is Debit. <span class="d2rl-since">Union field</span></td></tr>
<tr><td><span class="d2rl-name">edit</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/existing-item-edit">ExistingItemEdit</a></td><td>The reversible field changes to apply when kind is Edit. <span class="d2rl-since">Union field</span></td></tr>
<tr><td><span class="d2rl-name">move</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/existing-item-move">ExistingItemMove</a></td><td>The destination to use when kind is Move. <span class="d2rl-since">Union field</span></td></tr>
<tr><td><span class="d2rl-name">reservedData</span></td><td><span class="d2rl-type">uint8_t[32]</span></td><td>Reserved storage for the union. No value of kind selects this field. <span class="d2rl-since">Union field</span></td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/item/existing-item-transaction">Items::ExistingItemTransaction</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

