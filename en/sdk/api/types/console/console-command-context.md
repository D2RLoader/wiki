---
title: ConsoleCommandContext
description: >-
  Holds the command input and the plugin context. D2RLoader fills this structure
  for the command callback.
published: true
date: '2026-12-06T23:08:33.907Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:33.907Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/console.h</span></div>

<p>The structure and its text are valid only during the callback.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">contextSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The structure size in bytes. D2RLoader sets it to ConsoleCommandContextSize.</td></tr>
<tr><td><span class="d2rl-name">inputLength</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The input length in bytes, excluding the null terminator. D2RLoader reports at most 512 bytes.</td></tr>
<tr><td><span class="d2rl-name">nameLength</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The length in bytes of the primary command name, excluding the null terminator. The maximum is 64 bytes.</td></tr>
<tr><td><span class="d2rl-name">argsLength</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of bytes in args. Zero means no arguments.</td></tr>
<tr><td><span class="d2rl-name">input</span></td><td><span class="d2rl-type">const char*</span></td><td>The original command line before parsing. Use inputLength as the byte count.</td></tr>
<tr><td><span class="d2rl-name">name</span></td><td><span class="d2rl-type">const char*</span></td><td>The registered primary name in ASCII lowercase, even if the player entered an alias. It is null-terminated.</td></tr>
<tr><td><span class="d2rl-name">args</span></td><td><span class="d2rl-type">const char*</span></td><td>The text after the command name, with surrounding ASCII whitespace removed. Read only argsLength bytes. There may be no null terminator at the end of the arguments.</td></tr>
<tr><td><span class="d2rl-name">plugin</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a></td><td>The context of the plugin that registered the command. It cannot be null.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t[4]</span></td><td>Reserved for future use. D2RLoader sets these values to zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/console/console-command-callback">ConsoleCommandCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/console">All types of D2RLPlugin/console.h</a></p>

