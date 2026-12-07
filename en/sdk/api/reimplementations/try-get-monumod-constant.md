---
title: TryGetMonumodConstant
description: Reads the constants value of one MonUMod row from the loaded data tables.
published: true
date: '2026-12-07T01:03:12.867Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:12.867Z'
---

<div class="d2rl-signature"><span class="d2rl-type">bool</span> TryGetMonumodConstant( <span class="d2rl-type">uint8_t</span> gameVersion, <span class="d2rl-type">uint32_t</span> rowId, <span class="d2rl-type">int32_t*</span> outValue )</div>

<div class="d2rl-tags"><span>Ordinal 2006</span><span>Owning thread</span><span>API v0.2.0</span><span>D2RLPlugin/reimplementation_exports.h</span></div>

<p>The function reads the data tables, so call it on the thread that loaded them while they are loaded. D2RLoader does not check the calling thread. outValue does not change when the function returns false.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">uint8_t</span> gameVersion<br>The table bank: GameVersionClassic, GameVersionLod, or GameVersionRotw.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">uint32_t</span> rowId<br>The zero-based MonUMod row.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">int32_t*</span> outValue<br>Receives the constants value as a signed number.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">bool</span> <br>true when outValue has the value. false when outValue is null, gameVersion is not valid, the tables are not loaded, or rowId is outside the table.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/reimplementations">The list of Reimplemented functions</a></p>

