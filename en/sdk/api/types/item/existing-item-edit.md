---
title: Items::ExistingItemEdit
description: >-
  Describes reversible changes that the plugin requests in an existing item
  transaction. Use Debit to change quantity.
published: true
date: '2026-12-06T23:08:51.147Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:51.147Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">fields</span></td><td><span class="d2rl-type">uint32_t</span></td><td>A nonzero mask of the Durability, Identified, and ItemLevel bits of EditField. Other bits are invalid.</td></tr>
<tr><td><span class="d2rl-name">stateFlags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Set ItemStateIdentified to identify the item or zero to clear it. Set zero if fields does not select Identified.</td></tr>
<tr><td><span class="d2rl-name">durability</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The new current durability, from zero to the item's maximum, when fields selects Durability.</td></tr>
<tr><td><span class="d2rl-name">itemLevel</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The new native item level, from 1 to INT32_MAX, when fields selects ItemLevel.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/item/existing-item-operation">Items::ExistingItemOperation</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

