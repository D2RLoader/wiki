---
title: ConsoleCommandRegistration
description: >-
  Describes a console command. The plugin fills this structure before it
  registers the command.
published: true
date: '2026-12-06T23:08:34.065Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:34.065Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/console.h</span></div>

<p>D2RLoader copies the text during the call. It stores the callback and userData pointer for later calls.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">registrationSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to ConsoleCommandRegistrationSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Zero uses normal behavior. Use ConsoleCommandHidden to omit the command from lists and completion. Use ConsoleCommandSuppressEcho to omit the console line that shows the command and its arguments.</td></tr>
<tr><td><span class="d2rl-name">name</span></td><td><span class="d2rl-type">const char*</span></td><td>The primary name as a null-terminated string of 1 to 64 bytes with no ASCII whitespace. D2RLoader matches names without regard to ASCII case.</td></tr>
<tr><td><span class="d2rl-name">description</span></td><td><span class="d2rl-type">const char*</span></td><td>The description shown in help. Supply null or a null-terminated string. D2RLoader keeps at most 512 bytes.</td></tr>
<tr><td><span class="d2rl-name">callback</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/console/console-command-callback">ConsoleCommandCallback</a></td><td>The function that runs the command. It cannot be null.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>A plugin-owned pointer that D2RLoader passes unchanged to the callback. It may be null.</td></tr>
<tr><td><span class="d2rl-name">usage</span></td><td><span class="d2rl-type">const char*</span></td><td>The argument syntax shown in help and for invalid arguments. Supply null or a null-terminated string. D2RLoader keeps at most 256 bytes.</td></tr>
<tr><td><span class="d2rl-name">aliases</span></td><td><span class="d2rl-type">const char*</span></td><td>Alternate names separated by commas or ASCII whitespace. Supply null or a null-terminated string. D2RLoader keeps at most 512 bytes and applies the primary name rules to each alias.</td></tr>
<tr><td><span class="d2rl-name">scope</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/console/console-command-scope">ConsoleCommandScope</a></td><td>Whether the command can run on a remote host. Zero selects LocalOnly.</td></tr>
<tr><td><span class="d2rl-name">access</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/console/console-command-access">ConsoleCommandAccess</a></td><td>The permission required to run the command. Zero selects Any.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uintptr_t[3]</span></td><td>Reserved for a later SDK release. Keep it zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/plugin-api/register-console-command">PluginApi.registerConsoleCommand</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/console">All types of D2RLPlugin/console.h</a></p>

