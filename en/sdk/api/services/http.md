---
title: HttpService
description: The 2 functions of HttpService, declared in D2RLPlugin/http.h.
published: true
date: '2026-12-07T00:59:22.245Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:04.384Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/http">Types of http.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/http/result">Result</a> HttpService.<a href="/en/sdk/api/services/http/cancel">cancel</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/http">RequestHandle</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Cancels a pending request owned by this plugin. A successful cancellation prevents its response callback.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/http/result">Result</a> HttpService.<a href="/en/sdk/api/services/http/send">send</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/http/request">const Request*</a> request, <a class="d2rl-type" href="/en/sdk/api/types/http/response-callback">ResponseCallback</a> callback, <span class="d2rl-type">void*</span> userData, <a class="d2rl-type" href="/en/sdk/api/types/http">RequestHandle*</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Starts an asynchronous HTTP request. D2RLoader copies the URL, headers, and body before send returns.</p>
</div>

