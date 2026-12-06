---
title: Mutations::InlineHookRequest
description: Describes an inline hook. The plugin fills this structure for stageInlineHook.
published: true
date: '2026-12-06T23:09:01.213Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:01.213Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/mutations.h</span></div>

<p>The plugin must declare PluginFlags::NativeHooks. D2RLoader copies the expected bytes during staging. After commit succeeds, use getInlineHookOriginal for a function pointer that calls the original code.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to InlineHookRequestSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Inline hook flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">rva</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The byte offset from the base of D2R.exe at which to install the hook.</td></tr>
<tr><td><span class="d2rl-name">expected</span></td><td><span class="d2rl-type">const void*</span></td><td>The original code bytes to check before installing the hook. The pointer must not be null.</td></tr>
<tr><td><span class="d2rl-name">expectedSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of original code bytes to check. Supply 5 through MaxPatchSize bytes.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">target</span></td><td><span class="d2rl-type">void*</span></td><td>The address of the plugin's hook function. It must not be null.</td></tr>
<tr><td><span class="d2rl-name">reserved2</span></td><td><span class="d2rl-type">uintptr_t</span></td><td>Reserved for future use. Set this field to zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/mutation/stage-inline-hook">MutationService.stageInlineHook</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/mutations">All types of D2RLPlugin/mutations.h</a></p>

