---
title: Items::AffixAugmentRequest
description: >-
  Describes the plugin's request to add one eligible prefix or suffix to an
  existing Magic or Rare item.
published: true
date: '2026-12-06T23:08:50.285Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:50.285Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/item.h</span></div>

<p>The target and payment can be stored items in the player's inventory, Cube, personal stash, or a custom page, or items on the cursor. Shared stash items are not supported. A lower maximum can enforce a plugin's crafting rule. The requested maximums cannot exceed the game's limits for the item.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to AffixAugmentRequestSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Augmentation flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">player</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a></td><td>The handle of the player who owns the target and any payment item.</td></tr>
<tr><td><span class="d2rl-name">item</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a></td><td>The handle of the Magic or Rare item that receives the new affix.</td></tr>
<tr><td><span class="d2rl-name">paymentItem</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a></td><td>The handle of a different item to consume as payment. Use InvalidItemHandle for a free operation.</td></tr>
<tr><td><span class="d2rl-name">paymentQuantity</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The logical quantity to consume, or zero for a free operation. A whole payment cannot contain socketed items. The service can consume part of a stack or the whole payment item.</td></tr>
<tr><td><span class="d2rl-name">selection</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/affix-selection">AffixSelection</a></td><td>Selects a random eligible affix or requests the exact affixId.</td></tr>
<tr><td><span class="d2rl-name">kind</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/affix-kind">AffixKind</a></td><td>Selects Prefix or Suffix. RandomEligible can also use Either.</td></tr>
<tr><td><span class="d2rl-name">affixId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The one-based combined ID used by ItemInfo for ExplicitId. Use zero for RandomEligible.</td></tr>
<tr><td><span class="d2rl-name">maxPrefixes</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The allowed prefix count after the change. Zero uses the native side limit: one for Magic or three for Rare.</td></tr>
<tr><td><span class="d2rl-name">maxSuffixes</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The allowed suffix count after the change. Zero uses the native side limit: one for Magic or three for Rare.</td></tr>
<tr><td><span class="d2rl-name">maxAffixes</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The allowed total after the change. Zero uses the native limit: two for Magic, four for Rare jewels, or six for other Rare items.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved. Set this field to zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/item/augment-item-affix">ItemService.augmentItemAffix</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

