---
title: ChatCommands::Callback
description: >-
  Handles a registered command on the local client's UI thread, during chat
  command dispatch.
published: true
date: '2026-12-06T23:08:27.557Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:27.557Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> ChatCommands::Callback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">const char*</span> arguments, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Called on the UI thread</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/chat_commands.h</span></div>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the command.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">const char*</span> arguments<br>Borrowed UTF-8 text valid only during the callback. The text starts after the whitespace that separates the command and its arguments. It can be empty. D2RLoader does not change the rest of the text.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer the plugin supplied at registration. It can be null.</div></div>
</div>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/chat-command/register-command">ChatCommandService.registerCommand</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/chat-commands">All types of D2RLPlugin/chat_commands.h</a></p>

