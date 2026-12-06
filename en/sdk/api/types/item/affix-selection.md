---
title: Items::AffixSelection
description: Selects whether the plugin requests a random affix or specifies its ID.
published: true
date: '2026-12-06T23:08:50.718Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:50.718Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">RandomEligible</span></td><td>0</td><td>Rolls an eligible affix of the requested kind. Set affixId to zero.</td></tr>
<tr><td><span class="d2rl-type">ExplicitId</span></td><td>1</td><td>Requests one combined affix ID. The plugin must specify Prefix or Suffix.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/item/affix-augment-request">Items::AffixAugmentRequest</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

