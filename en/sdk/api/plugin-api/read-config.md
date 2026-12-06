---
title: PluginApi.readConfig
description: >-
  Reads the plugin config file as text. D2RLoader requires two consecutive reads
  to match.
published: true
date: '2026-12-06T22:22:47.543Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:22:47.543Z'
---

<div class="d2rl-signature"><span class="d2rl-type">bool</span> readConfig( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <span class="d2rl-type">char*</span> output, <span class="d2rl-type">uint32_t</span> outputSize, <span class="d2rl-type">uint32_t*</span> requiredSize )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/context.h</span></div>

<p>To ask for the buffer size, pass null for output and provide requiredSize. This first call returns false.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx<br>The plugin context. It must contain a config path and must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">char*</span> output<br>Receives the file text and a final null character. It may be null to ask for the size.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">uint32_t</span> outputSize<br>The buffer size in bytes, including space for the final null character.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">uint32_t*</span> requiredSize<br>Receives the required size in bytes, including the final null character. It may be null. D2RLoader sets it after reading the file, even if output is null or too small.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">bool</span> <br>True if D2RLoader copies the text. False if there is no usable path, the file is missing, a read fails, the file exceeds 1 MiB, the two reads differ, or output is null or too small.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/plugin-api">All functions of PluginApi</a></p>

