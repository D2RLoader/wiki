---
title: ThreadService.runOnUiThread
description: Queues a callback for a later update of the local game's root widget.
published: true
date: '2026-12-06T23:08:23.166Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:23.166Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/threads/result">Result</a> runOnUiThread( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/threads/callback">Callback</a> callback, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Any thread</span><span>After load</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/threads.h</span></div>

<p>This call does not wait for the callback. D2RLoader runs it at most once and discards it if the plugin unloads first.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the active plugin.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/threads/callback">Callback</a> callback<br>The non-null function to run on the UI thread.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>A pointer passed unchanged to the callback. It can be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/threads/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader queued the callback.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The UI queue already holds 1,024 callbacks.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or callback is null.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get access to an active plugin for this context.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not add the callback to the queue.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a structured exception during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/thread">All functions of ThreadService</a></p>

