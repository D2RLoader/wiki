---
title: PluginApi.writeConsoleMessage
description: >-
  Writes a message to the local D2R console. It does nothing if the console does
  not exist.
published: true
date: '2026-12-07T00:59:05.655Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:22:53.210Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> writeConsoleMessage( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <span class="d2rl-type">const char*</span> message, <a class="d2rl-type" href="/en/sdk/api/types/console/console-message-kind">ConsoleMessageKind</a> kind )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>UI thread</span><span>Any time</span><span>API v0.2.0</span><span>D2RLPlugin/context.h</span></div>

<p>D2RLoader does not check the calling thread and does not queue the message. From another thread, queue a UI task with ThreadService and write the message there.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx<br>The plugin context. D2RLoader ignores it, so it may be null.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">const char*</span> message<br>A null-terminated string. Null and empty strings have no effect. A newline starts a new line.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/console/console-message-kind">ConsoleMessageKind</a> kind<br>The message kind. An unknown value is treated as Output.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/plugin-api">All functions of PluginApi</a></p>

