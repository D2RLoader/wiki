---
title: Mutations::RelayRequest
description: >-
  Describes an image relay that jumps to an executable address. The plugin fills
  this structure for stageRelay.
published: true
date: '2026-12-06T23:09:01.495Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:01.495Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.5.0</span><span>D2RLPlugin/mutations.h</span></div>

<p>A relay occupies a 16-byte slot in D2R.exe. Only relay operations can write inside the relay section. Each plugin load can use up to 256 slots. Cancel frees slots that D2RLoader has not started writing. Once a write starts, D2RLoader never reuses that slot in the same process, even after rollback or unload. It counts toward the limit until the plugin loads again.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to RelayRequestSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Relay flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">target</span></td><td><span class="d2rl-type">const void*</span></td><td>The destination address, usually a plugin function. It must point to committed executable memory.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/mutation/stage-relay">MutationService.stageRelay</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/mutations">All types of D2RLPlugin/mutations.h</a></p>

