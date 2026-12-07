---
title: ChatCommandService
description: The 4 functions of ChatCommandService, declared in D2RLPlugin/chat_commands.h.
published: true
date: '2026-12-07T01:37:08.895Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:22:53.850Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/chat-commands">Types of chat_commands.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/chat-commands/result">Result</a> ChatCommandService.<a href="/en/sdk/api/services/chat-command/post-local-line">postLocalLine</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">const char*</span> text ) <span class="d2rl-flag">v0.5.0</span> <span class="d2rl-flag d2rl-new">NEW</span></div>
<p>Posts one line to the local player's system chat from any plugin code. It sends no network packet.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/chat-commands/result">Result</a> ChatCommandService.<a href="/en/sdk/api/services/chat-command/register-command">registerCommand</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">const char*</span> name, <a class="d2rl-type" href="/en/sdk/api/types/chat-commands/callback">Callback</a> callback, <span class="d2rl-type">void*</span> userData ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Registers a slash command for the local player's chat input.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/chat-commands/result">Result</a> ChatCommandService.<a href="/en/sdk/api/services/chat-command/reply">reply</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">const char*</span> text ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Posts a message to the local player's system chat. It sends no network packet.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/chat-commands/result">Result</a> ChatCommandService.<a href="/en/sdk/api/services/chat-command/unregister-command">unregisterCommand</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">const char*</span> name ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Removes a chat command that this plugin registered.</p>
</div>

