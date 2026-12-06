---
title: LoadPluginFn
description: >-
  Initializes a plugin after D2RLoader accepts its information and prepares its
  context.
published: true
date: '2026-12-06T23:08:34.976Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:34.976Z'
---

<div class="d2rl-signature"><span class="d2rl-type">bool</span> LoadPluginFn( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Called on the owning thread</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/context.h</span></div>

<p>D2RLoader calls the D2RLoaderLoadPlugin export on the startup thread, before game initialization.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx<br>The non-null context for this plugin. Use the same pointer when calling the SDK.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">bool</span> <br>True if initialization succeeded and D2RLoader can finish loading the plugin. False aborts the load.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/types/context">All types of D2RLPlugin/context.h</a></p>

