---
title: Items::ItemEdit
description: >-
  Describes an edit that the plugin requests on an existing item. The item keeps
  its handle and native unit.
published: true
date: '2026-12-06T23:08:53.114Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:53.114Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<p>D2RLoader cannot safely reverse the game's 3/2 base stat adjustment for ethereal items. An edit cannot turn the ethereal state off.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to ItemEditSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Edit flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">fields</span></td><td><span class="d2rl-type">uint32_t</span></td><td>A nonzero mask of EditField bits that selects the values to change.</td></tr>
<tr><td><span class="d2rl-name">stateFlags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The requested ItemStateIdentified and ItemStateEthereal bits. Only the states selected by fields change.</td></tr>
<tr><td><span class="d2rl-name">quantity</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The new positive stack quantity or gold amount, at most INT32_MAX and subject to the stack limit where applicable.</td></tr>
<tr><td><span class="d2rl-name">durability</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The new current durability, from zero to the maximum, for an item with durability.</td></tr>
<tr><td><span class="d2rl-name">itemLevel</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The new native item level, from 1 to INT32_MAX.</td></tr>
<tr><td><span class="d2rl-name">socketCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The new total socket count. It cannot exceed six or the item's limit, or be less than the occupied socket count.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/item/edit-item">ItemService.editItem</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

