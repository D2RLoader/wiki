---
title: CanEquipItemPair
description: >-
  Tells if a unit can hold two items in its two hands at the same time, with the
  item-pair rules of D2R 3.2.
published: true
date: '2026-12-07T01:38:18.955Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:12.216Z'
---

<div class="d2rl-signature"><span class="d2rl-type">bool</span> CanEquipItemPair( <span class="d2rl-type">void*</span> unit, <span class="d2rl-type">void*</span> firstItem, <span class="d2rl-type">void*</span> secondItem, <span class="d2rl-type">int32_t</span> bodyLocation, <span class="d2rl-type">uint32_t</span> flags )</div>

<div class="d2rl-tags"><span>Ordinal 2003</span><span>Owning thread</span><span>API v0.2.0</span><span>D2RLPlugin/reimplementation_exports.h</span></div>

<p>The checks run in this order: 1. true when one item is null, or when one item shoots the other, for example a bow and arrows. 2. false when one item is a quiver type, or when the unit uses one of the items with two hands. 3. With CanEquipItemPairEnforceCharStatsOffHandRestriction: false when the Warlock off-hand rule of CharStats refuses the pair. 4. One weapon and one other item give true. Two items that are not weapons give false. Two weapons outside a hand location give true. 5. Two weapons in a hand location need a Barbarian, an Assassin with two items of item type 68, or a monster whose MonStats arm item types match the items. Each other unit, and a null unit, gives false. Call it on the thread that owns the unit and the items: the game thread for units of the host game, the UI thread for client units. D2RLoader does not check the calling thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">void*</span> unit<br>The unit that holds the items (D2R Unit), or null.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">void*</span> firstItem<br>The first item unit (D2R Unit), or null.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> secondItem<br>The second item unit (D2R Unit), or null.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">int32_t</span> bodyLocation<br>The body location of firstItem. 4 and 11 are the right hand, 5 and 12 the left hand.</div></div>
<div><span class="d2rl-n">5</span><div><span class="d2rl-type">uint32_t</span> flags<br>0, or CanEquipItemPairEnforceCharStatsOffHandRestriction to also apply the CharStats off-hand rule of the Warlock.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">bool</span> <br>true when the unit can hold both items, false when it cannot.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/reimplementations">The list of Reimplemented functions</a></p>

