---
title: PluginApi.patchWrite
description: >-
  Writes an integer to the loaded D2R.exe image after checking the current
  bytes.
published: true
date: '2026-12-06T22:22:43.242Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:22:43.242Z'
---

<div class="d2rl-signature"><span class="d2rl-type">bool</span> patchWrite( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <span class="d2rl-type">uint64_t</span> rva, <span class="d2rl-type">const void*</span> expected, <span class="d2rl-type">uint32_t</span> expectedSize, <span class="d2rl-type">uint64_t</span> value, <span class="d2rl-type">uint32_t</span> size )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/context.h</span></div>

<p>D2RLoader applies this change immediately. A failed write or restore can leave changed bytes in memory.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx<br>The plugin context. It must not be null. D2RLoader needs its plugin ID to record the patch.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">uint64_t</span> rva<br>The byte offset from the base of D2R.exe. The range must not overlap the relay section.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">const void*</span> expected<br>The current bytes to match. This buffer must not be null.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">uint32_t</span> expectedSize<br>The number of expected bytes. It must equal size.</div></div>
<div><span class="d2rl-n">5</span><div><span class="d2rl-type">uint64_t</span> value<br>The integer to write. D2RLoader writes its low size bytes in little-endian order.</div></div>
<div><span class="d2rl-n">6</span><div><span class="d2rl-type">uint32_t</span> size<br>The number of bytes to write: 1, 2, 4, or 8.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">bool</span> <br>True if D2RLoader writes and records the patch. False if size is unsupported, the range is invalid or overlaps the relay section, expected is null, the sizes differ, D2RLoader cannot compare the bytes, the bytes differ, or D2RLoader cannot write or record the patch. If recording fails, D2RLoader tries to restore the expected bytes.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/plugin-api">All functions of PluginApi</a></p>

