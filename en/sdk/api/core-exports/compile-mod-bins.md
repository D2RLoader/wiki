---
title: CompileModBins
description: >-
  Compiles the Excel TXT tables of a mod to BIN files in its folder-style .mpq.
  It unloads and loads the game data tables.
published: true
date: '2026-12-07T01:03:10.219Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:10.219Z'
---

<div class="d2rl-signature"><span class="d2rl-type">bool</span> CompileModBins( <span class="d2rl-type">const wchar_t*</span> modName, <span class="d2rl-type">BinCompileResult*</span> result, <span class="d2rl-type">char*</span> errorBuffer, <span class="d2rl-type">size_t</span> errorBufferSize )</div>

<div class="d2rl-tags"><span>Ordinal 11</span><span>Owning thread</span><span>API v0.2.0</span><span>D2RLPlugin/core_exports.h</span></div>

<p>Only one compilation runs at a time. D2RLoader does not check the calling thread, and it does not check if a game runs. Call it on the thread that loaded the game data tables. In the game client, this is the UI thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">const wchar_t*</span> modName<br>The name of a mod with a folder-style .mpq. If modName is null or empty, D2RLoader uses the active mod.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">BinCompileResult*</span> result<br>Receives the counts and the flags of the compilation, also when the call fails. Can be null.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">char*</span> errorBuffer<br>A buffer for the error text. D2RLoader writes an empty text when the call succeeds. Can be null.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">size_t</span> errorBufferSize<br>The size of errorBuffer in bytes, with the null terminator. D2RLoader cuts a longer text.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">bool</span> <br>true if the compilation ran and no table failed. false if the mod is not valid, is missing, or has a packed .mpq, no mod is active, a compilation runs already, the launch parameters of the game are not available, or a table failed.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/core-exports">The list of D2RCore exports</a></p>

