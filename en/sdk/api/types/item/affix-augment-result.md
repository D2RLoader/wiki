---
title: Items::AffixAugmentResult
description: >-
  Holds the outcome that D2RLoader writes to the plugin's buffer for
  augmentItemAffix.
published: true
date: '2026-12-06T23:08:50.431Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:50.431Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/item.h</span></div>

<p>An ordinary failure leaves both items unchanged. RollbackFailed means D2RLoader cannot guarantee this. D2RLoader then rejects further affix changes until the next game session. A result write can fail after a change commits.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. Set it to AffixAugmentResultSize before the call. D2RLoader also writes that size.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Augmentation result flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">failure</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/affix-augment-failure">AffixAugmentFailure</a></td><td>The reason D2RLoader recorded for a failed change, or None if it recorded no specific reason.</td></tr>
<tr><td><span class="d2rl-name">appliedKind</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/affix-kind">AffixKind</a></td><td>The side of the affix that D2RLoader added: Prefix or Suffix on success.</td></tr>
<tr><td><span class="d2rl-name">appliedAffixId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The added affix's one-based combined ID on success.</td></tr>
<tr><td><span class="d2rl-name">appliedSlot</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The added affix's zero-based position, from 0 to 2, among prefixes or suffixes on success.</td></tr>
<tr><td><span class="d2rl-name">affixesBefore</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The total prefix and suffix count that D2RLoader read before the change, once it validates the item state.</td></tr>
<tr><td><span class="d2rl-name">affixesAfter</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The total prefix and suffix count after a successful change.</td></tr>
<tr><td><span class="d2rl-name">paymentConsumed</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The amount of payment consumed on success. It is zero for a free change.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved. D2RLoader writes zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/item/augment-item-affix">ItemService.augmentItemAffix</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

