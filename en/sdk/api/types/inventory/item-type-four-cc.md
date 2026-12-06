---
title: Inventory::ItemTypeFourCC
description: >-
  Holds a D2 item type code as four bytes. D2RLoader copies the code from
  ItemTypes for item policy callbacks.
published: true
date: '2026-12-06T23:08:47.757Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:47.757Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<p>Use MakeItemTypeFourCC to build a code to compare with a callback value.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">value</span></td><td><span class="d2rl-type">char[4]</span></td><td>One to four ASCII characters from the ItemTypes code column. Short TXT codes have trailing zero bytes.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/inventory/is-item-type-code-known">InventoryService.isItemTypeCodeKnown</a></li>
<li><a href="/en/sdk/api/types/inventory/item-policy-request">Inventory::ItemPolicyRequest</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/inventory">All types of D2RLPlugin/inventory.h</a></p>

