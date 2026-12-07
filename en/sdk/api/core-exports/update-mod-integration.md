---
title: UpdateModIntegration
description: >-
  Adds the missing D2RLoader files to the d2rloader folder of a mod. The console
  command "d2rl update" does the same.
published: true
date: '2026-12-07T01:03:10.003Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:10.003Z'
---

<div class="d2rl-signature"><span class="d2rl-type">bool</span> UpdateModIntegration( <span class="d2rl-type">const wchar_t*</span> modName, <span class="d2rl-type">char*</span> errorBuffer, <span class="d2rl-type">size_t</span> errorBufferSize )</div>

<div class="d2rl-tags"><span>Ordinal 9</span><span>Any thread</span><span>API v0.2.0</span><span>D2RLPlugin/core_exports.h</span></div>

<p>The mod must have a d2rloader folder already. Use InitModIntegration to create it.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">const wchar_t*</span> modName<br>The name of a folder in the mods folder. If modName is null or empty, D2RLoader uses the active mod.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">char*</span> errorBuffer<br>A buffer for the error text. D2RLoader writes an empty text when the call succeeds. Can be null.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">size_t</span> errorBufferSize<br>The size of errorBuffer in bytes, with the null terminator. D2RLoader cuts a longer text.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">bool</span> <br>true if the files are complete after the call. false on a failure, for example: the name is not valid, no mod is active, the mod folder, the mod archive, or the d2rloader folder is missing, or a file could not be written. errorBuffer then holds the reason.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/core-exports">The list of D2RCore exports</a></p>

