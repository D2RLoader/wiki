---
title: PluginApi.logInfo
description: Writes an informational entry to the plugin log.
published: true
date: '2026-12-06T22:22:25.945Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:22:25.945Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> logInfo( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <span class="d2rl-type">const char*</span> message )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/context.h</span></div>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx<br>The plugin context. A null context or a context without a log has no effect.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">const char*</span> message<br>A null-terminated string. Null writes an empty message. Long entries are truncated.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/plugin-api">All functions of PluginApi</a></p>

