---
title: InlineHookRegistration
description: Describes an inline hook that a plugin requests at an address in D2R.exe.
published: true
date: '2026-12-07T01:37:46.692Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:43.121Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>API v0.2.0</span><span>D2RLPlugin/hooks.h</span></div>

<p>Fill this structure before you call installInlineHook. The plugin must set the NativeHooks flag in PluginInfo.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">registrationSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to InlineHookRegistrationSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">rva</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The offset from the base of the loaded D2R.exe image. The checked range cannot be in the relay section.</td></tr>
<tr><td><span class="d2rl-name">expected</span></td><td><span class="d2rl-type">const void*</span></td><td>The non-null buffer of expected game bytes. D2RLoader reads it during installation before it creates the hook.</td></tr>
<tr><td><span class="d2rl-name">expectedSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The nonzero number of bytes in expected to compare with the game image.</td></tr>
<tr><td><span class="d2rl-name">target</span></td><td><span class="d2rl-type">void*</span></td><td>The non-null replacement function that receives calls to the hooked address.</td></tr>
<tr><td><span class="d2rl-name">original</span></td><td><span class="d2rl-type">void**</span></td><td>Optional output for the function pointer that calls through to the original code. Null skips this output. Use the pointer only after a successful installation and while the hook is installed.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uintptr_t[4]</span></td><td>Reserved storage. Set all entries to zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/plugin-api/install-inline-hook">PluginApi.installInlineHook</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/hooks">All types of D2RLPlugin/hooks.h</a></p>

