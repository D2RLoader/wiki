---
title: Mutations::Rel32PatchRequest
description: >-
  Describes a near relative call or jump. The plugin fills this structure for
  stageRel32Patch.
published: true
date: '2026-12-06T23:09:01.352Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:01.352Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/mutations.h</span></div>

<p>D2RLoader copies the expected bytes before stageRel32Patch returns. Commit writes the five-byte instruction and fills any remaining bytes in the patch with NOPs.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to Rel32PatchRequestSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Relative patch flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">rva</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The byte offset from the base of D2R.exe at which to write the instruction.</td></tr>
<tr><td><span class="d2rl-name">expected</span></td><td><span class="d2rl-type">const void*</span></td><td>The original bytes for the entire patch range. Supply a nonnull pointer to expectedSize bytes.</td></tr>
<tr><td><span class="d2rl-name">expectedSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of bytes in expected. It must match size, even if commit replaces part of the range with NOPs.</td></tr>
<tr><td><span class="d2rl-name">kind</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/patching/rel32-patch-kind">Rel32PatchKind</a></td><td>The instruction to write. Select Call or Jump.</td></tr>
<tr><td><span class="d2rl-name">targetRva</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The destination as a byte offset from the base of D2R.exe. Use a relay RVA for a destination outside D2R.exe. The same plugin must have staged the relay in this transaction or written it in one that is still committed.</td></tr>
<tr><td><span class="d2rl-name">size</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The total number of bytes to write, including the instruction and any NOPs. Supply 5 through MaxPatchSize bytes.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. Set this field to zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/mutation/stage-rel32-patch">MutationService.stageRel32Patch</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/mutations">All types of D2RLPlugin/mutations.h</a></p>

