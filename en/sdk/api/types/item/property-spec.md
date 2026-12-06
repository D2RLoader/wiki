---
title: Items::PropertySpec
description: >-
  Describes one property that the plugin asks the game to apply during item
  creation.
published: true
date: '2026-12-06T23:08:54.261Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:54.261Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<p>A property uses one Properties.txt row, not an ItemStatCost.txt stat. The game applies it through its Cube recipe engine, so one property can change several stats. Set minimum and maximum equal for an exact value.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">propertyId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The numeric *Id of the Properties.txt row to apply.</td></tr>
<tr><td><span class="d2rl-name">parameter</span></td><td><span class="d2rl-type">int32_t</span></td><td>The parameter for that Properties.txt row. Many ordinary properties use zero.</td></tr>
<tr><td><span class="d2rl-name">minimum</span></td><td><span class="d2rl-type">int32_t</span></td><td>The lower bound of the property's value. It cannot exceed maximum.</td></tr>
<tr><td><span class="d2rl-name">maximum</span></td><td><span class="d2rl-type">int32_t</span></td><td>The upper bound of the property's value, in the units that the property uses.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/item/item-create-spec">Items::ItemCreateSpec</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

