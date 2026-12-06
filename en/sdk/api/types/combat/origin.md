---
title: Combat::Origin
description: Identifies the path that started a Crushing Blow or timed state effect.
published: true
date: '2026-12-06T23:08:30.720Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:30.720Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Native</span></td><td>0</td><td>A direct call from game code, for example from a skill or a curse.</td></tr>
<tr><td><span class="d2rl-type">ItemCrushingBlow</span></td><td>1</td><td>The Crushing Blow effect of an item stat.</td></tr>
<tr><td><span class="d2rl-type">MirroredBlades</span></td><td>2</td><td>Crushing Blow from the Mirrored Blades skill rule.</td></tr>
<tr><td><span class="d2rl-type">ItemOpenWounds</span></td><td>3</td><td>The timed state from an item's Open Wounds stat.</td></tr>
<tr><td><span class="d2rl-type">ItemSlow</span></td><td>4</td><td>The timed state from an item's slow effect.</td></tr>
<tr><td><span class="d2rl-type">Burn</span></td><td>5</td><td>Fire damage over time from an attack, skill, or item.</td></tr>
<tr><td><span class="d2rl-type">Poison</span></td><td>6</td><td>Poison damage over time from an attack, skill, or item.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/combat/crushing-blow-event">Combat::CrushingBlowEvent</a></li>
<li><a href="/en/sdk/api/types/combat/timed-state-event">Combat::TimedStateEvent</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/combat">All types of D2RLPlugin/combat.h</a></p>

