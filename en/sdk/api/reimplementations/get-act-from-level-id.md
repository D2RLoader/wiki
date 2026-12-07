---
title: GetActFromLevelId
description: Returns the zero-based act of a level from the Act column of its Levels row.
published: true
date: '2026-12-07T01:38:19.508Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:13.304Z'
---

<div class="d2rl-signature"><span class="d2rl-type">uint8_t</span> GetActFromLevelId( <span class="d2rl-type">uint8_t</span> gameVersion, <span class="d2rl-type">int32_t</span> levelId )</div>

<div class="d2rl-tags"><span>Ordinal 2008</span><span>Owning thread</span><span>API v0.5.0</span><span>D2RLPlugin/reimplementation_exports.h</span></div>

<p>The game function that this export replaces uses the start levels of the acts instead. The function reads the data tables, so call it on the thread that loaded them while they are loaded, for example in a game callback. D2RLoader does not check the calling thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">uint8_t</span> gameVersion<br>The table bank: GameVersionClassic, GameVersionLod, or GameVersionRotw.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">int32_t</span> levelId<br>The level ID, from 1 to 65,535.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">uint8_t</span> <br>The act, from 0 to 4. 0 also when levelId is outside the range, the Levels row does not exist, or the act of the row is 5 or more.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/reimplementations">The list of Reimplemented functions</a></p>

