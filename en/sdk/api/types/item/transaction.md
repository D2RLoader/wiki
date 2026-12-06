---
title: Items::Transaction
description: >-
  Describes an exchange of existing items for new items. The plugin fills it for
  executeTransaction.
published: true
date: '2026-12-06T23:08:55.291Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:55.291Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<p>D2RLoader does not commit if validation, creation, placement, or capacity checks fail. It destroys staged outputs and attempts to restore any inputs that it detached before commit.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to TransactionSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Exchange flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">player</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a></td><td>The handle of the player associated with all inputs and outputs.</td></tr>
<tr><td><span class="d2rl-name">inputCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of entries in inputs, from 1 to MaxTransactionInputs.</td></tr>
<tr><td><span class="d2rl-name">outputCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of entries in outputs, from zero to MaxTransactionOutputs.</td></tr>
<tr><td><span class="d2rl-name">inputs</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/transaction-input">const TransactionInput*</a></td><td>The non-null array of inputs to consume.</td></tr>
<tr><td><span class="d2rl-name">outputs</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/item-create-spec">const ItemCreateSpec*</a></td><td>The array of creation specs, all with the same structSize, or null if outputCount is zero.</td></tr>
<tr><td><span class="d2rl-name">outputItems</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle*</a></td><td>The writable array for the output handles, or null if outputCount is zero. D2RLoader writes handles after commit.</td></tr>
<tr><td><span class="d2rl-name">outputCapacity</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of handles that outputItems can hold. It must be at least outputCount.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved. Set this field to zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/item/execute-transaction">ItemService.executeTransaction</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

