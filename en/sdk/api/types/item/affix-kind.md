---
title: Items::AffixKind
description: >-
  Identifies whether an affix is a prefix or suffix, or allows either when
  choosing a random affix.
published: true
date: '2026-12-06T23:08:50.576Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:50.576Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Either</span></td><td>0</td><td>Lets D2RLoader choose between sides with room and an eligible affix. Use only with RandomEligible.</td></tr>
<tr><td><span class="d2rl-type">Prefix</span></td><td>1</td><td>Selects or identifies an affix from MagicPrefix.</td></tr>
<tr><td><span class="d2rl-type">Suffix</span></td><td>2</td><td>Selects or identifies an affix from MagicSuffix.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/item/affix-augment-request">Items::AffixAugmentRequest</a></li>
<li><a href="/en/sdk/api/types/item/affix-augment-result">Items::AffixAugmentResult</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

