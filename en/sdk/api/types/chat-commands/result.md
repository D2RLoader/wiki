---
title: ChatCommands::Result
description: >-
  Reports the result of registering or removing a chat command or posting local
  chat text.
published: true
date: '2026-12-06T23:08:27.711Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:27.711Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/chat_commands.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>D2RLoader registered or removed the command, or posted the text to local chat.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>A required argument is missing, or a name or message fails validation.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>2</td><td>D2RLoader could not store a registration, or the call has no required chat callback or local game.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>3</td><td>A plugin already registered the name, ignoring ASCII case.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>4</td><td>No plugin registered the name to remove.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>5</td><td>D2RLoader could not obtain the required access for the plugin.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>6</td><td>A different plugin owns the command to remove.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>7</td><td>The plugin called postLocalLine from a thread other than the UI thread. <span class="d2rl-since">Since SDK 0.5.0</span> <span class="d2rl-new">NEW</span></td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/chat-command/post-local-line">ChatCommandService.postLocalLine</a></li>
<li><a href="/en/sdk/api/services/chat-command/register-command">ChatCommandService.registerCommand</a></li>
<li><a href="/en/sdk/api/services/chat-command/reply">ChatCommandService.reply</a></li>
<li><a href="/en/sdk/api/services/chat-command/unregister-command">ChatCommandService.unregisterCommand</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/chat-commands">All types of D2RLPlugin/chat_commands.h</a></p>

