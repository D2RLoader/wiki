---
title: ThreadService.runOnGameThread
description: Queues a callback for a later update of the current game on the host.
published: true
date: '2026-12-06T23:08:23.009Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:23.009Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/threads/result">Result</a> runOnGameThread( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/threads/callback">Callback</a> callback, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Any thread</span><span>After load</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/threads.h</span></div>

<p>This call does not wait for the callback. D2RLoader runs it at most once and discards it if the plugin unloads first. D2RLoader also discards it if the game session no longer matches when it processes the queue. Change items and use native item pointers only from a game callback. A remote TCP/IP client must ask the host.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the active plugin.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/threads/callback">Callback</a> callback<br>The non-null function to run on the game thread.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>A pointer passed unchanged to the callback. It can be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/threads/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader queued the callback for the current game session.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>There is no active game, the caller is a remote TCP/IP client, or D2RLoader could not queue the callback.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The game queue already holds 1,024 callbacks.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or callback is null.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get access to an active plugin for this context.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a structured exception during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/thread">All functions of ThreadService</a></p>

