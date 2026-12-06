---
title: Items::ExistingItemOperationKind
description: Selects the payload that the plugin supplies in an ExistingItemOperation.
published: true
date: '2026-12-06T23:08:51.568Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:51.568Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Debit</span></td><td>1</td><td>Uses debit to reduce the amount without consuming the whole item.</td></tr>
<tr><td><span class="d2rl-type">Edit</span></td><td>2</td><td>Uses edit to change reversible fields on the item.</td></tr>
<tr><td><span class="d2rl-type">Move</span></td><td>3</td><td>Uses move to place the same item in a storage grid.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/item/existing-item-operation">Items::ExistingItemOperation</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

