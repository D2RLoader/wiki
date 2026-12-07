---
title: GetNamespacedStringIdOrDefault
description: >-
  Returns the string number of a key such as d2r:Key or mymod:Key. Give the
  number to GetNamespacedStringById.
published: true
date: '2026-12-07T01:38:19.730Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:13.736Z'
---

<div class="d2rl-signature"><span class="d2rl-type">uint16_t</span> GetNamespacedStringIdOrDefault( <span class="d2rl-type">const StringView*</span> key, <span class="d2rl-type">uint16_t</span> missing )</div>

<div class="d2rl-tags"><span>Ordinal 2010</span><span>Any thread</span><span>API v0.5.0</span><span>D2RLPlugin/reimplementation_exports.h</span></div>

<p>When the string tables are not loaded, the function returns missing and writes an error to the log. When they are loaded, a key of only digits, from 0 to 65535, is a game string number, and the function returns it. A key without a namespace uses d2r. A string of a package gets a number from a shared pool the first time. When no table has the key, the function returns missing. It also writes an error to the log, except for a d2r key. A key with a wrong format also returns missing and writes an error to the log. The tables are protected by a lock, so D2RLoader accepts a call from any thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">const StringView*</span> key<br>The key. data does not need to end with a NUL byte. Null or an empty key returns missing.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">uint16_t</span> missing<br>The number to return when the key has no string.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">uint16_t</span> <br>The string number, or missing.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/reimplementations">The list of Reimplemented functions</a></p>

