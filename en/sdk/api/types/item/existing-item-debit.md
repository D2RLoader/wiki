---
title: Items::ExistingItemDebit
description: >-
  Describes a partial debit that the plugin requests in an existing item
  transaction.
published: true
date: '2026-12-06T23:08:50.999Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:50.999Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">quantity</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The positive amount to subtract from the logical quantity. At least one must remain.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved. Set this field to zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/item/existing-item-operation">Items::ExistingItemOperation</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

