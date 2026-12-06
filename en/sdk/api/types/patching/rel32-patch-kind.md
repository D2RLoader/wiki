---
title: Rel32PatchKind
description: Selects the instruction that a plugin asks patchRel32 to write.
published: true
date: '2026-12-06T23:09:12.037Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:12.037Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/patching.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Jump</span></td><td>1</td><td>Writes a near jump to the target with a signed 32-bit relative displacement.</td></tr>
<tr><td><span class="d2rl-type">Call</span></td><td>2</td><td>Writes a near call to the target with a signed 32-bit relative displacement.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/plugin-api/patch-rel32">PluginApi.patchRel32</a></li>
<li><a href="/en/sdk/api/types/mutations/rel32-patch-request">Mutations::Rel32PatchRequest</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/patching">All types of D2RLPlugin/patching.h</a></p>

