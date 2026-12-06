---
title: ChatCommandService.reply
description: Posts a message to the local player's system chat. It sends no network packet.
published: true
date: '2026-12-06T22:23:16.147Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:23:16.147Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/chat-commands/result">Result</a> reply( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">const char*</span> text )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Inside its callback</span><span>After load</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/chat_commands.h</span></div>

<p>Call this function from this plugin's chat command callback, on the same thread, before the callback returns. A callback that has already started can still reply while the plugin unloads.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context that the callback received.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">const char*</span> text<br>A nonempty, null-terminated UTF-8 string of at most MaxReplyBytes bytes.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/chat-commands/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader passed the message to local system chat.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null, or text is null, empty, unreadable, too long, or not valid UTF-8.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The call does not come from the current chat command callback for this context.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/chat-command">All functions of ChatCommandService</a></p>

