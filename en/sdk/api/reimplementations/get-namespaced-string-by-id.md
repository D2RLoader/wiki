---
title: GetNamespacedStringById
description: >-
  Returns the text of a string number in the current language, or the
  missing-string text of the game.
published: true
date: '2026-12-07T01:38:19.841Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:13.957Z'
---

<div class="d2rl-signature"><span class="d2rl-type">const char*</span> GetNamespacedStringById( <span class="d2rl-type">uint16_t</span> id )</div>

<div class="d2rl-tags"><span>Ordinal 2011</span><span>Any thread</span><span>API v0.5.0</span><span>D2RLPlugin/reimplementation_exports.h</span></div>

<p>Get the number of a key from GetNamespacedStringIdOrDefault. D2RLoader keeps the text of each string until the process ends, also after a reload of the string tables. The missing-string text belongs to the game. Copy the text before you keep it. The tables are protected by a lock, so D2RLoader accepts a call from any thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">uint16_t</span> id<br>The string number.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">const char*</span> <br>The UTF-8 text. The missing-string text when the tables are not loaded or the number has no string.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/reimplementations">The list of Reimplemented functions</a></p>

