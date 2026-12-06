---
title: PluginApi.writeConfig
description: >-
  Writes the full plugin config file. It replaces the contents of an existing
  file.
published: true
date: '2026-12-06T22:22:51.953Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:22:51.953Z'
---

<div class="d2rl-signature"><span class="d2rl-type">bool</span> writeConfig( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <span class="d2rl-type">const char*</span> tomlText )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/context.h</span></div>

<p>A true result confirms the write. It does not confirm that the text is valid TOML. If the write changes multiplayer compatibility, an active TCP/IP host must start a new game before accepting more players.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx<br>The plugin context. It must contain a config path and must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">const char*</span> tomlText<br>Null-terminated TOML text. Null writes an empty file.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">bool</span> <br>True if D2RLoader writes the file. False if the context has no usable config path, D2RLoader cannot create the parent directory, or it cannot write the file.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/plugin-api">All functions of PluginApi</a></p>

