---
title: GetItemHandednessForUnit
description: >-
  Tells if a unit uses an item with one hand, two hands, or one or two hands.
  The class of a player can change the result.
published: true
date: '2026-12-07T01:03:11.998Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:11.998Z'
---

<div class="d2rl-signature"><span class="d2rl-type">int32_t</span> GetItemHandednessForUnit( <span class="d2rl-type">void*</span> unit, <span class="d2rl-type">void*</span> item, <span class="d2rl-type">uint8_t</span> policy )</div>

<div class="d2rl-tags"><span>Ordinal 2002</span><span>Owning thread</span><span>API v0.2.0</span><span>D2RLPlugin/reimplementation_exports.h</span></div>

<p>A Barbarian uses an item with the 1or2handed flag with one or two hands. A Warlock uses a two-handed melee weapon with one hand when policy is ItemHandednessForceOneHandedPolicy, or when policy is ItemHandednessUseCharStatsPolicy and the CharStats row of the Warlock sets TwoHandedDamageAsOneHanded. When D2RLoader cannot read that CharStats row, the result is TwoHanded for ItemHandednessUseCharStatsPolicy and OneHanded for ItemHandednessForceOneHandedPolicy. For all other units the 2handed flag of the item decides. Call it on the thread that owns the unit and the item: the game thread for units of the host game, the UI thread for client units. D2RLoader does not check the calling thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">void*</span> unit<br>The unit that uses the item (D2R Unit), or null for no class rules.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">void*</span> item<br>The item unit (D2R Unit).</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">uint8_t</span> policy<br>ItemHandednessUseCharStatsPolicy or ItemHandednessForceOneHandedPolicy.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">int32_t</span> <br>ItemHandednessOneHanded, ItemHandednessTwoHanded, or ItemHandednessOneOrTwoHand. ItemHandednessOneHanded also when item is null, is not an item, or has no Misc row.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/reimplementations">The list of Reimplemented functions</a></p>

