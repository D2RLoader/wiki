---
title: GenerateUnitCastId
description: >-
  Returns a new cast-group ID of a game. The game uses this ID to track damage
  and the next-hit delay of one cast.
published: true
date: '2026-12-07T01:03:12.428Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:12.428Z'
---

<div class="d2rl-signature"><span class="d2rl-type">uint32_t</span> GenerateUnitCastId( <span class="d2rl-type">void*</span> game )</div>

<div class="d2rl-tags"><span>Ordinal 2004</span><span>Game thread</span><span>API v0.2.0</span><span>D2RLPlugin/reimplementation_exports.h</span></div>

<p>The counter of the game goes from 0x7FFFFFFE back to 1. The function changes the counter of the game, so call it on the game thread. D2RLoader does not check the calling thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">void*</span> game<br>The game of the host (D2R Game), or null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">uint32_t</span> <br>The new cast-group ID, or 0xFFFFFFFF when game is null.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/reimplementations">The list of Reimplemented functions</a></p>

