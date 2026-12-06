---
title: PluginApi.patchRel32
description: >-
  Writes a relative jump or call with a signed 32-bit displacement after
  checking the current bytes.
published: true
date: '2026-12-06T22:22:42.019Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:22:42.019Z'
---

<div class="d2rl-signature"><span class="d2rl-type">bool</span> patchRel32( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <span class="d2rl-type">uint64_t</span> rva, <span class="d2rl-type">const void*</span> expected, <span class="d2rl-type">uint32_t</span> expectedSize, <span class="d2rl-type">uint64_t</span> targetRva, <span class="d2rl-type">uint32_t</span> size, <a class="d2rl-type" href="/en/sdk/api/types/patching/rel32-patch-kind">Rel32PatchKind</a> kind )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/context.h</span></div>

<p>D2RLoader applies this change immediately. It fills any bytes after the five-byte instruction with NOPs. A failed write or restore can leave changed bytes in memory.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx<br>The plugin context. It must not be null. D2RLoader needs its plugin ID to record the patch.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">uint64_t</span> rva<br>The byte offset from the base of D2R.exe. The range must not overlap the relay section.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">const void*</span> expected<br>The current bytes to match. This buffer must not be null.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">uint32_t</span> expectedSize<br>The number of expected bytes. It must equal size.</div></div>
<div><span class="d2rl-n">5</span><div><span class="d2rl-type">uint64_t</span> targetRva<br>The target byte offset inside D2R.exe. It must be outside the relay section.</div></div>
<div><span class="d2rl-n">6</span><div><span class="d2rl-type">uint32_t</span> size<br>The number of bytes to replace, including any NOPs. It must be at least 5.</div></div>
<div><span class="d2rl-n">7</span><div><a class="d2rl-type" href="/en/sdk/api/types/patching/rel32-patch-kind">Rel32PatchKind</a> kind<br>Jump or Call.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">bool</span> <br>True if D2RLoader writes and records the patch. False if kind is invalid, size is below 5, the source range or target is invalid or overlaps the relay section, the target is out of reach, expected is null, the sizes differ, D2RLoader cannot prepare or compare the bytes, the bytes differ, or D2RLoader cannot write or record the patch. If recording fails, D2RLoader tries to restore the expected bytes.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/plugin-api">All functions of PluginApi</a></p>

