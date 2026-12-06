---
title: Items::TransactionInput
description: Describes one item that the plugin wants to consume in an exchange.
published: true
date: '2026-12-06T23:08:55.437Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:55.437Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">item</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a></td><td>The handle of an item that belongs to the transaction's player. Use each handle only once in the transaction.</td></tr>
<tr><td><span class="d2rl-name">quantity</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The positive logical quantity to consume. A non-stackable item other than gold counts as one. A partial debit updates the stack or gold in place. Committing a whole debit destroys the item.</td></tr>
<tr><td><span class="d2rl-name">socketedItemPolicy</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/socketed-item-policy">SocketedItemPolicy</a></td><td>Whether a whole debit can destroy items inserted into the consumed item's sockets.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/item/transaction">Items::Transaction</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

