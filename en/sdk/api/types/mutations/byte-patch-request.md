---
title: Mutations::BytePatchRequest
description: >-
  Describes a replacement of game bytes. The plugin fills this structure for
  stageBytePatch.
published: true
date: '2026-12-06T23:09:00.640Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:00.640Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/mutations.h</span></div>

<p>D2RLoader copies both byte arrays before stageBytePatch returns. The arrays must have the same size.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to BytePatchRequestSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Byte patch flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">rva</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The byte offset from the base of D2R.exe at which to replace the bytes.</td></tr>
<tr><td><span class="d2rl-name">expected</span></td><td><span class="d2rl-type">const void*</span></td><td>The original bytes to compare at commit. Supply a nonnull pointer to expectedSize bytes.</td></tr>
<tr><td><span class="d2rl-name">expectedSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of bytes in expected. Set it to size.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">bytes</span></td><td><span class="d2rl-type">const void*</span></td><td>The replacement bytes to write at commit. Supply a nonnull pointer to size bytes.</td></tr>
<tr><td><span class="d2rl-name">size</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of replacement bytes. Supply 1 through MaxPatchSize bytes (1 MiB).</td></tr>
<tr><td><span class="d2rl-name">reserved2</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. Set this field to zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/mutation/stage-byte-patch">MutationService.stageBytePatch</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/mutations">All types of D2RLPlugin/mutations.h</a></p>

