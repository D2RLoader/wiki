---
title: GetPluginInfoFn
description: >-
  Supplies the plugin information before D2RLoader decides whether to load the
  plugin.
published: true
date: '2026-12-06T23:08:34.816Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:34.816Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/lifecycle/plugin-info">const PluginInfo*</a> GetPluginInfoFn(  )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Called on the owning thread</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/context.h</span></div>

<p>D2RLoader calls the D2RLoaderGetPluginInfo export on the startup thread, before game initialization.</p>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/lifecycle/plugin-info">const PluginInfo*</a> <br>Plugin information, or null to decline loading. Keep the structure and its strings valid through load.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/types/context">All types of D2RLPlugin/context.h</a></p>

