---
title: GetModBuildVersion
description: >-
  Returns the game data build number of the active mod, from the file
  data/global/dataversionbuild.txt of the mod.
published: true
date: '2026-12-07T01:38:17.630Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:09.571Z'
---

<div class="d2rl-signature"><span class="d2rl-type">uint32_t</span> GetModBuildVersion(  )</div>

<div class="d2rl-tags"><span>Ordinal 7</span><span>Any thread</span><span>API v0.2.0</span><span>D2RLPlugin/core_exports.h</span></div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">uint32_t</span> <br>The build number. 0 if no mod is active, the mod has no such file, or the file does not hold only a number.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/core-exports">The list of D2RCore exports</a></p>

