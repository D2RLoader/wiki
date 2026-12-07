---
title: CastAmplifyDamage
description: >-
  Rolls the chance of a unit to cast Amplify Damage. On success, it curses the
  targets in a radius around the unit.
published: true
date: '2026-12-07T01:38:19.400Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:13.085Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> CastAmplifyDamage( <span class="d2rl-type">void*</span> game, <span class="d2rl-type">void*</span> unit )</div>

<div class="d2rl-tags"><span>Ordinal 2007</span><span>Game thread</span><span>API v0.2.0</span><span>D2RLPlugin/reimplementation_exports.h</span></div>

<p>The chance is the constants value of MonUMod row 34. With the 3.2 curse rule of the setting d2rcore.game_rules.bind_demon_curse_selection, a monster with the alternate curse flag uses row 35. Some monster flags (mask 0x0410) stop the cast. The roll advances the seed of the unit. The skill level is the unit level divided by 5, plus 1. The radius comes from the Skills row of skill 66 and is between 1 and 40. The function does nothing when game or unit is null. It changes the host game, so call it on the game thread. D2RLoader does not check the calling thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">void*</span> game<br>The game of the host (D2R Game), or null.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">void*</span> unit<br>The unit that casts the curse (D2R Unit), usually a monster, or null.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/reimplementations">The list of Reimplemented functions</a></p>

