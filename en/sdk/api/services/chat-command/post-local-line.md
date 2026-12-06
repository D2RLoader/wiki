---
title: ChatCommandService.postLocalLine
description: >-
  Posts one line to the local player's system chat from any plugin code. It
  sends no network packet.
published: true
date: '2026-12-06T22:22:56.547Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:22:56.547Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/chat-commands/result">Result</a> postLocalLine( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">const char*</span> text )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>UI thread</span><span>Any time</span><span>Since SDK 0.5.0</span><span>D2RLPlugin/chat_commands.h</span></div>

<p>Use this function for a message that does not answer a chat command, for example from a timer, a network message, or a task of the thread service. Only the local player sees the line. The function works on the UI thread only. On another thread, queue a UI task with ThreadService and call it there. D2RLoader does not keep a line for later. When the function does not return Success, the line is not shown. D2RLoader passes the text to the game unchanged. Check HasChatCommandServiceField with ChatCommandServicePostLocalLineFieldEnd before the call. D2RLoader 1.4.0 does not have this function.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">const char*</span> text<br>A nonempty, null-terminated UTF-8 string of at most MaxReplyBytes bytes.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/chat-commands/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader passed the line to local system chat.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null, or text is null, empty, unreadable, too long, or not valid UTF-8.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call did not come from the UI thread.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The local player is not in a game.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not obtain access for context. The context must belong to a loading or active plugin.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/chat-command">All functions of ChatCommandService</a></p>

