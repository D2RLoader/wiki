---
title: Items::ExistingItemTransactionResult
description: >-
  Holds the batch outcome. The plugin supplies the buffer and D2RLoader fills it
  for executeExistingItemTransaction.
published: true
date: '2026-12-06T23:08:51.856Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:51.856Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. Set it to ExistingItemTransactionResultSize before the call. D2RLoader also writes that size.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Batch result flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">committedOperationCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of operations committed. The failure result contains zero.</td></tr>
<tr><td><span class="d2rl-name">failureIndex</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The zero-based index of the failed operation, or NoFailedOperation on success or if no operation was identified.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/item/execute-existing-item-transaction">ItemService.executeExistingItemTransaction</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

