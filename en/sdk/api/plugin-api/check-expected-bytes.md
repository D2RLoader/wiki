---
title: PluginApi.checkExpectedBytes
description: >-
  Compares bytes in the loaded D2R.exe image with the expected bytes. It does
  not change memory.
published: true
date: '2026-12-06T22:22:11.473Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:22:11.473Z'
---

<div class="d2rl-signature"><span class="d2rl-type">bool</span> checkExpectedBytes( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <span class="d2rl-type">uint64_t</span> rva, <span class="d2rl-type">const void*</span> expected, <span class="d2rl-type">uint32_t</span> expectedSize )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/context.h</span></div>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx<br>The plugin context for logging. It may be null.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">uint64_t</span> rva<br>The byte offset from the base of D2R.exe.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">const void*</span> expected<br>The bytes to match. This buffer must not be null.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">uint32_t</span> expectedSize<br>The number of bytes to compare. It must be greater than zero.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">bool</span> <br>True if all bytes match. False if the range is invalid, expected is null, D2RLoader cannot compare the bytes, or the bytes differ.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/plugin-api">All functions of PluginApi</a></p>

