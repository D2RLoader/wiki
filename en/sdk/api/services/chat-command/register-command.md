---
title: ChatCommandService.registerCommand
description: Registers a slash command for the local player's chat input.
published: true
date: '2026-12-06T22:23:14.595Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:23:14.595Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/chat-commands/result">Result</a> registerCommand( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">const char*</span> name, <a class="d2rl-type" href="/en/sdk/api/types/chat-commands/callback">Callback</a> callback, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/chat_commands.h</span></div>

<p>D2RLoader copies the name and matches it without regard to ASCII case. Native commands take priority even if a plugin registers the same name. A command registered during load becomes visible only after the plugin loads successfully. The chat input suggests plugin commands as the player types. Plugin commands do not appear in /help. The callback receives the unchanged UTF-8 text after the whitespace that separates the command and its arguments. The text can be empty and is valid only until the callback returns. D2RLoader removes the registration if the plugin fails to load or unloads.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">const char*</span> name<br>A null-terminated name of 1 to MaxNameBytes bytes. Use ASCII letters, digits, underscores, or hyphens. Omit the slash.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/chat-commands/callback">Callback</a> callback<br>A non-null function that runs on the client chat thread when the player enters the command.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">void*</span> userData<br>A pointer that D2RLoader passes unchanged to the callback. It can be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/chat-commands/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader registered the command.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>A plugin already registered the name, regardless of ASCII case.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>callback is null, or name is null, empty, unreadable, too long, or uses a character outside the allowed set.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not obtain access for context. The context must belong to a loading or active plugin.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader caught an exception while it tried to add the registration.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/chat-command">All functions of ChatCommandService</a></p>

