---
title: Version
description: Returns the version of D2RLoader as text, for example "1.4.1".
published: true
date: '2026-12-07T01:38:16.985Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:08.247Z'
---

<div class="d2rl-signature"><span class="d2rl-type">const char*</span> Version(  )</div>

<div class="d2rl-tags"><span>Ordinal 1</span><span>Any thread</span><span>API v0.2.0</span><span>D2RLPlugin/core_exports.h</span></div>

<p>The text is a constant in D2RCore.dll. It stays valid while D2RCore.dll is loaded. Do not change or free it.</p>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">const char*</span> <br>A null-terminated text with the D2RLoader version. It is never null.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/core-exports">The list of D2RCore exports</a></p>

