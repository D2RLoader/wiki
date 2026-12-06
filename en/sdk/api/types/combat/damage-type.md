---
title: Combat::DamageType
description: >-
  Identifies the damage component that D2RLoader selected from the hit. These
  values are not game element IDs.
published: true
date: '2026-12-06T23:08:30.020Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:30.020Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Physical</span></td><td>0</td><td>The physical amount, separate from elemental damage.</td></tr>
<tr><td><span class="d2rl-type">Fire</span></td><td>1</td><td>The direct fire amount, separate from a burn state.</td></tr>
<tr><td><span class="d2rl-type">Lightning</span></td><td>2</td><td>The lightning amount of the hit.</td></tr>
<tr><td><span class="d2rl-type">Cold</span></td><td>3</td><td>The cold damage amount, not the cold duration.</td></tr>
<tr><td><span class="d2rl-type">Magic</span></td><td>4</td><td>The magic damage amount, separate from fire, lightning, and cold.</td></tr>
<tr><td><span class="d2rl-type">Poison</span></td><td>5</td><td>The poison damage amount that the game applies over time, not the poison duration.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/combat/damage-event">Combat::DamageEvent</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/combat">All types of D2RLPlugin/combat.h</a></p>

