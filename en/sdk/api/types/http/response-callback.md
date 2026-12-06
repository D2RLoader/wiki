---
title: Http::ResponseCallback
description: >-
  Receives the final result of a request. D2RLoader calls it at most once for
  each accepted request.
published: true
date: '2026-12-06T23:08:44.008Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:44.008Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> Http::ResponseCallback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/http/response">const Response*</a> response, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Called on a worker thread</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/http.h</span></div>

<p>A successful cancel prevents the call. The callback can start before send returns. D2RLoader starts delivery only if it can obtain access for the plugin. The response, its headers and strings, and its body are valid only during the call.</p>

<p>At most eight D2RLoader worker threads run these callbacks. Keep each call short. D2RLoader never calls this function on the game or UI thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that sent the request. It cannot be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/http/response">const Response*</a> response<br>The response for the request. It cannot be null.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer supplied to send. It may be null.</div></div>
</div>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/http/send">HttpService.send</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/http">All types of D2RLPlugin/http.h</a></p>

