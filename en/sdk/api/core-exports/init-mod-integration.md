---
title: InitModIntegration
description: >-
  Adds the d2rloader folder and its files to a mod. The console command "d2rl
  init" does the same.
published: true
date: '2026-12-07T01:03:09.789Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:09.789Z'
---

<div class="d2rl-signature"><span class="d2rl-type">bool</span> InitModIntegration( <span class="d2rl-type">const wchar_t*</span> modName, <span class="d2rl-type">char*</span> errorBuffer, <span class="d2rl-type">size_t</span> errorBufferSize )</div>

<div class="d2rl-tags"><span>Ordinal 8</span><span>Any thread</span><span>API v0.2.0</span><span>D2RLPlugin/core_exports.h</span></div>

<p>If the mod folder does not exist, D2RLoader creates it with a .mpq folder and a modinfo.json file. If the d2rloader folder exists already, D2RLoader adds no files to it. For a folder-style .mpq, D2RLoader also writes data/global/dataversionbuild.txt when it is missing.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">const wchar_t*</span> modName<br>The name of a folder in the mods folder. If modName is null or empty, D2RLoader uses the active mod.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">char*</span> errorBuffer<br>A buffer for the error text. D2RLoader writes an empty text when the call succeeds. Can be null.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">size_t</span> errorBufferSize<br>The size of errorBuffer in bytes, with the null terminator. D2RLoader cuts a longer text.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">bool</span> <br>true if the mod has the d2rloader folder after the call. false on a failure, for example: the name is not valid, no mod is active, the mod archive is missing, or a file or folder could not be created. errorBuffer then holds the reason.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/core-exports">The list of D2RCore exports</a></p>

