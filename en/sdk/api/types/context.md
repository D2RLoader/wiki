---
title: Types of context.h
description: 'The types of D2RLPlugin/context.h: 1 struct, 3 callback types.'
published: true
date: '2026-12-06T23:08:34.675Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:34.675Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/context/plugin-context">PluginContext</a></td><td>Holds the data and API table for one plugin. D2RLoader fills it and passes it to the plugin during load.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Callback types</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/context/get-plugin-info-fn">GetPluginInfoFn</a></td><td>Supplies the plugin information before D2RLoader decides whether to load the plugin.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/context/load-plugin-fn">LoadPluginFn</a></td><td>Initializes a plugin after D2RLoader accepts its information and prepares its context.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/context/unload-plugin-fn">UnloadPluginFn</a></td><td>Lets the plugin release its resources when D2RLoader unloads it. The D2RLoaderUnloadPlugin export is optional.</td><td>0.2.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

