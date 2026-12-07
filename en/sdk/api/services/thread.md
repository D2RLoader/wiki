---
title: ThreadService
description: The 2 functions of ThreadService, declared in D2RLPlugin/threads.h.
published: true
date: '2026-12-07T01:00:15.830Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:22.874Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/threads">Types of threads.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/threads/result">Result</a> ThreadService.<a href="/en/sdk/api/services/thread/run-on-game-thread">runOnGameThread</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/threads/callback">Callback</a> callback, <span class="d2rl-type">void*</span> userData ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Queues a callback for a later update of the current game on the host.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/threads/result">Result</a> ThreadService.<a href="/en/sdk/api/services/thread/run-on-ui-thread">runOnUiThread</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/threads/callback">Callback</a> callback, <span class="d2rl-type">void*</span> userData ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Queues a callback for a later update of the local game's root widget.</p>
</div>

