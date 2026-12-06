---
title: Inventory::IterationAction
description: >-
  Tells D2RLoader whether to visit more items after an ItemCallback call. The
  plugin returns this value.
published: true
date: '2026-12-06T23:08:47.894Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:47.894Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Continue</span></td><td>0</td><td>Visit the next matching item, if there is one.</td></tr>
<tr><td><span class="d2rl-type">Stop</span></td><td>1</td><td>End this enumeration and return Success.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/inventory/item-callback">Inventory::ItemCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/inventory">All types of D2RLPlugin/inventory.h</a></p>

