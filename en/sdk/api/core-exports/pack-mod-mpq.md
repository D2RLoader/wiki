---
title: PackModMpq
description: >-
  Packs the folder-style .mpq of a mod into one MPQ file with the name <mod
  >.packed.mpq, next to the .mpq folder.
published: true
date: '2026-12-07T01:38:18.071Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:10.435Z'
---

<div class="d2rl-signature"><span class="d2rl-type">bool</span> PackModMpq( <span class="d2rl-type">const PackMpqRequest*</span> request, <span class="d2rl-type">PackMpqResult*</span> result )</div>

<div class="d2rl-tags"><span>Ordinal 12</span><span>Any thread</span><span>API v0.2.0</span><span>D2RLPlugin/core_exports.h</span></div>

<p>Only one packing runs at a time. The request selects the mod and the options, and it receives the output path and the error text.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">const PackMpqRequest*</span> request<br>The mod, the flags, and the output buffers. If request or its modName is null, D2RLoader packs the active mod. A null request uses the default options: with a listfile, without Excel TXT files.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">PackMpqResult*</span> result<br>Receives the counts of the packing. All fields are 0 when the call fails. Can be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">bool</span> <br>true if D2RLoader wrote the MPQ file. false if the mod is not valid, is missing, or has a packed .mpq, no mod is active, a packing runs already, the folder has only skipped Excel TXT files, or the MPQ file could not be written. The error buffer of the request then holds the reason.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/core-exports">The list of D2RCore exports</a></p>

