---
title: HttpService.cancel
description: >-
  Cancels a pending request owned by this plugin. A successful cancellation
  prevents its response callback.
published: true
date: '2026-12-07T00:59:22.637Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:04.525Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/http/result">Result</a> cancel( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/http">RequestHandle</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>API v0.2.0</span><span>D2RLPlugin/http.h</span></div>

<p>After a successful cancel, the request no longer counts toward the request limit. Plugin unload cancels the pending requests and waits for the response callbacks that already have access to the plugin.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It cannot be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/http">RequestHandle</a> handle<br>The handle from send. It cannot be InvalidRequestHandle.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/http/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The request was canceled and its response callback will not run.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The result is final and its callback is ready to queue, queued, or running.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The handle is unknown, or the request already finished or was canceled.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The handle belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null or handle is InvalidRequestHandle.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not obtain cleanup access for the plugin.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not look up or cancel the request because of an internal error.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a structured exception during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/http">All functions of HttpService</a></p>

