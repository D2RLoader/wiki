---
title: GetLevelIdFromUnit
description: >-
  Returns the ID of the level that a unit is in. It reads the level through the
  current room of the unit.
published: true
date: '2026-12-07T01:38:18.619Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:11.537Z'
---

<div class="d2rl-signature"><span class="d2rl-type">int32_t</span> GetLevelIdFromUnit( <span class="d2rl-type">const void*</span> unit )</div>

<div class="d2rl-tags"><span>Ordinal 2000</span><span>Owning thread</span><span>API v0.2.0</span><span>D2RLPlugin/reimplementation_exports.h</span></div>

<p>Objects, items, and tiles use their static path. All other units use their dynamic path. Call it on the thread that owns the unit: the game thread for a unit of the host game, the UI thread for a client unit. D2RLoader does not check the calling thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">const void*</span> unit<br>The game unit (D2R Unit), or null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">int32_t</span> <br>The level ID, or 0 when unit is null or the unit has no room or no level.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/reimplementations">The list of Reimplemented functions</a></p>

