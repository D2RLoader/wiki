---
title: PluginApi.installInlineHook
description: >-
  Installs an inline hook in the loaded D2R.exe image after checking the current
  bytes.
published: true
date: '2026-12-06T22:22:18.427Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:22:18.427Z'
---

<div class="d2rl-signature"><span class="d2rl-type">bool</span> installInlineHook( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <a class="d2rl-type" href="/en/sdk/api/types/hooks/inline-hook-registration">const InlineHookRegistration*</a> hook )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/context.h</span></div>

<p>The plugin must opt in with PluginFlags::NativeHooks. During loading, call from the plugin's load callback. The hook runs where the game calls the hooked code. D2RLoader removes tracked hooks during plugin shutdown.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx<br>The plugin context. It must not be null. D2RLoader must know this plugin.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/hooks/inline-hook-registration">const InlineHookRegistration*</a> hook<br>The registration. It must not be null. Set registrationSize to at least InlineHookRegistrationRequiredSize. Set rva to a byte offset inside D2R.exe, outside the relay section. Provide non-null expected bytes, a nonzero expectedSize in bytes, and a non-null target function. Set original to a writable pointer if you need to call the original function. Otherwise, it may be null. D2RLoader uses the original field only if registrationSize includes it.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">bool</span> <br>True if D2RLoader enables and records the hook. False if the registration is invalid, D2RLoader cannot find the plugin, NativeHooks is not set, the range is invalid or overlaps the relay section, D2RLoader cannot compare the bytes, the bytes differ, or D2RLoader cannot initialize the hook system, create, enable, or record the hook, or catches an error while installing it.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/plugin-api">All functions of PluginApi</a></p>

