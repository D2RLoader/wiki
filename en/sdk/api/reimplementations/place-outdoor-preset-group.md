---
title: PlaceOutdoorPresetGroup
description: >-
  Places a preset in an outdoor level that the game generates now. It tries the
  inner cells of the level in a random order.
published: true
date: '2026-12-07T01:03:13.520Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:13.520Z'
---

<div class="d2rl-signature"><span class="d2rl-type">uint32_t</span> PlaceOutdoorPresetGroup( <span class="d2rl-type">uint8_t</span> gameVersion, <span class="d2rl-type">void*</span> level, <span class="d2rl-type">int32_t</span> presetId, <span class="d2rl-type">int32_t</span> variant, <span class="d2rl-type">int32_t</span> offset, <span class="d2rl-type">int32_t</span> flags )</div>

<div class="d2rl-tags"><span>Ordinal 2009</span><span>Owning thread</span><span>API v0.5.0</span><span>Target-specific</span><span>D2RLPlugin/reimplementation_exports.h</span></div>

<p>The order comes from the seed of the level, and the function advances that seed. At the first cell that the placement test of the game accepts, the function builds the preset and stops. Call it only on the thread that generates this level, while the outdoor grids exist. D2RLoader does not check the calling thread. The process stops when level or its outdoor layout is null, when the outdoor width or height is less than 2 or too large, or when the cell list cannot be allocated.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">uint8_t</span> gameVersion<br>The table bank: GameVersionClassic, GameVersionLod, or GameVersionRotw.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">void*</span> level<br>The DRLG level (D2R Level) that the game generates now.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">int32_t</span> presetId<br>The LvlPrest row of the preset.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">int32_t</span> variant<br>The variant of the preset. The game build function receives it.</div></div>
<div><span class="d2rl-n">5</span><div><span class="d2rl-type">int32_t</span> offset<br>The offset that the placement test of the game receives without a change.</div></div>
<div><span class="d2rl-n">6</span><div><span class="d2rl-type">int32_t</span> flags<br>The flags that the placement test of the game receives without a change.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">uint32_t</span> <br>1 when the function placed the preset, 0 when no cell accepted it.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/reimplementations">The list of Reimplemented functions</a></p>

