---
title: SetUnitCastId
description: >-
  Sets the cast-group ID of a unit, for example a missile. Get a new ID from
  GenerateUnitCastId.
published: true
date: '2026-12-07T01:38:19.176Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:12.646Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> SetUnitCastId( <span class="d2rl-type">void*</span> unit, <span class="d2rl-type">uint32_t</span> castId )</div>

<div class="d2rl-tags"><span>Ordinal 2005</span><span>Owning thread</span><span>API v0.2.0</span><span>D2RLPlugin/reimplementation_exports.h</span></div>

<p>The function does nothing when unit is null. Call it on the thread that owns the unit: the game thread for a unit of the host game, the UI thread for a client unit. D2RLoader does not check the calling thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">void*</span> unit<br>The unit (D2R Unit), or null.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">uint32_t</span> castId<br>The cast-group ID.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/reimplementations">The list of Reimplemented functions</a></p>

