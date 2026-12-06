---
title: Items::SocketedItemPolicy
description: >-
  Selects what to do with items inserted into the sockets of an item that will
  be destroyed.
published: true
date: '2026-12-06T23:08:54.884Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:54.884Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">RejectIfNotEmpty</span></td><td>0</td><td>Refuses to destroy an item that contains any socketed item.</td></tr>
<tr><td><span class="d2rl-type">DestroyContents</span></td><td>1</td><td>Permits destruction of the item and all items in its sockets.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/item/destroy-item">ItemService.destroyItem</a></li>
<li><a href="/en/sdk/api/types/item/transaction-input">Items::TransactionInput</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

