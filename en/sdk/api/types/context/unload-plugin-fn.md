---
title: UnloadPluginFn
description: >-
  Lets the plugin release its resources when D2RLoader unloads it. The
  D2RLoaderUnloadPlugin export is optional.
published: true
date: '2026-12-06T23:08:36.094Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:36.094Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> UnloadPluginFn(  )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Called on the owning thread</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/context.h</span></div>

<p>D2RLoader calls it on the startup thread if it cannot finish a load after D2RLoaderLoadPlugin succeeded. During explicit D2RCore unload, it runs on the thread that detaches D2RCore. Process termination skips this call.</p>

<p class="d2rl-up"><a href="/en/sdk/api/types/context">All types of D2RLPlugin/context.h</a></p>

