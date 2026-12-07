---
title: PrepareHostEnvironment
description: >-
  Prepares the environment manifest of a dedicated server that does not use the
  host UI of D2RLoader.
published: true
date: '2026-12-07T01:03:11.085Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:11.085Z'
---

<div class="d2rl-signature"><span class="d2rl-type">bool</span> PrepareHostEnvironment( <span class="d2rl-type">char*</span> errorBuffer, <span class="d2rl-type">size_t</span> errorBufferSize )</div>

<div class="d2rl-tags"><span>Ordinal 15</span><span>Owning thread</span><span>API v0.2.0</span><span>D2RLPlugin/core_exports.h</span></div>

<p>Call it after all game data is loaded and before players join. The manifest covers each game version that the server hosts. A second call succeeds and keeps the first manifest. The call fails when a game session is active. Call it on the thread that loaded the game data.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">char*</span> errorBuffer<br>A buffer for the error text. D2RLoader writes an empty text when the call succeeds. Can be null.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">size_t</span> errorBufferSize<br>The size of errorBuffer in bytes, with the null terminator. D2RLoader cuts a longer text.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">bool</span> <br>true if the manifest is ready. false if a game session is active or the manifest could not be built. errorBuffer then holds the reason.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/core-exports">The list of D2RCore exports</a></p>

