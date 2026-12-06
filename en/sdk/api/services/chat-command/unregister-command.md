---
title: ChatCommandService.unregisterCommand
description: Removes a chat command that this plugin registered.
published: true
date: '2026-12-06T22:23:18.475Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:23:18.475Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/chat-commands/result">Result</a> unregisterCommand( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">const char*</span> name )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/chat_commands.h</span></div>

<p>An invocation that D2RLoader already accepted can still run after this function returns. Keep its user data valid until the invocation returns. D2RLoader waits for these invocations before it unloads the plugin.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">const char*</span> name<br>The registered name without the slash. Use a null-terminated string of 1 to MaxNameBytes bytes. The lookup ignores ASCII case.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/chat-commands/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader removed the registration.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No plugin has a registration for this name.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>A different plugin owns the registration.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>name is null, empty, unreadable, or longer than MaxNameBytes bytes.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not obtain access for context. The context must belong to a loading, active, faulted, or closing plugin.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/chat-command">All functions of ChatCommandService</a></p>

