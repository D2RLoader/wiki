---
title: Items::ExistingItemTransaction
description: >-
  Describes a batch of changes to existing items. The plugin fills it for
  executeExistingItemTransaction.
published: true
date: '2026-12-06T23:08:51.709Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:51.709Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to ExistingItemTransactionSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Batch flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">player</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a></td><td>The handle of the player whose items the batch changes.</td></tr>
<tr><td><span class="d2rl-name">operationCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of entries in operations, from 1 to MaxExistingItemOperations.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">operations</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/existing-item-operation">const ExistingItemOperation*</a></td><td>The non-null array of operations. Every entry must have the same structSize.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/item/execute-existing-item-transaction">ItemService.executeExistingItemTransaction</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

