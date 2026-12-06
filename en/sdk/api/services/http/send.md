---
title: HttpService.send
description: >-
  Starts an asynchronous HTTP request. D2RLoader copies the URL, headers, and
  body before send returns.
published: true
date: '2026-12-06T23:08:04.707Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:04.707Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/http/result">Result</a> send( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/http/request">const Request*</a> request, <a class="d2rl-type" href="/en/sdk/api/types/http/response-callback">ResponseCallback</a> callback, <span class="d2rl-type">void*</span> userData, <a class="d2rl-type" href="/en/sdk/api/types/http">RequestHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>After load</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/http.h</span></div>

<p>Use GET, POST, PUT, PATCH, DELETE, or HEAD. Use HTTPS, or use HTTP with localhost, 127.0.0.1, or [::1]. URLs cannot include credentials. Local HTTP uses no proxy and does not follow redirects. HTTPS keeps normal certificate and host name checks and can redirect only to HTTPS. D2RLoader does not store cookies or send them automatically, even on redirects. To keep a session, read Set-Cookie from the response and supply a Cookie header in a later request.</p>

<p>Set structSize to RequestSize and set flags and reserved to zero. The URL, header names, and header values are null-terminated UTF-8. The URL must have 1 to 8,192 bytes. Supply at most 128 headers, with names of 1 to 256 bytes and values of 0 to 16,384 bytes. These lengths exclude the null terminator. Header names must be HTTP tokens. Header values cannot contain CR or LF. All headers share a 1 MiB limit, which includes four bytes of separator and line ending per header. The body can contain any bytes, up to 64 MiB. headers and body may be null if headerCount and bodySize, respectively, are zero.</p>

<p>After request setup, timeoutMs sets one deadline for connecting, sending, and receiving the headers and body. Its range is 0 to 2,147,483,647 milliseconds. Zero uses 30,000 milliseconds. maxResponseSize limits the body in bytes. Zero uses 8 MiB, and the maximum is 64 MiB. The response body budget is 64 MiB per plugin and 256 MiB total. If the body exceeds its limit or the buffer cannot grow within its budget, the callback gets the bytes that fit and a result of ResponseTooLarge or BudgetExhausted, respectively.</p>

<p>The callback reports the transport result separately from the HTTP status. A result of Success can have an HTTP error status such as 404. If the deadline stops the request, the callback reports Timeout. The response, its headers, strings, and body are valid only during the callback. At most eight D2RLoader worker threads run these callbacks. Keep callbacks short and use userData for per-request state rather than thread-local storage. Use ThreadService for UI or game work. A callback can start before send returns. D2RLoader starts delivery only if it can obtain access for an active plugin.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It cannot be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/http/request">const Request*</a> request<br>The request and its input data. It cannot be null.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/http/response-callback">ResponseCallback</a> callback<br>The function that receives the response on a worker thread. It cannot be null.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">void*</span> userData<br>The pointer to pass to callback. It may be null.</div></div>
<div><span class="d2rl-n">5</span><div><a class="d2rl-type" href="/en/sdk/api/types/http">RequestHandle*</a> handle<br>Receives the request handle on success. It cannot be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/http/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader accepted the request. This does not report the transport result or HTTP status.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The request limit is reached, or there is not enough budget for the initial response buffer. The request limit is 128 per plugin and 1,024 in total. Requests with callbacks waiting or running still count.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>flags or reserved is nonzero, or D2RLoader could not parse or accept the URL.</td></tr>
<tr><td><span class="d2rl-type">Timeout</span></td><td>WinHTTP reported a timeout during request setup.</td></tr>
<tr><td><span class="d2rl-type">TlsError</span></td><td>WinHTTP reported a TLS or certificate error during request setup.</td></tr>
<tr><td><span class="d2rl-type">NetworkError</span></td><td>WinHTTP reported another error during request setup.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>A required argument is null, structSize is too small, or the method, timeout, URL text, headers, body, or size limits fail validation.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not obtain access for the plugin, or the plugin is not active.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader caught an internal error, could not allocate memory, or could not prepare the runtime.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call, for example while reading input or writing handle.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/http">All functions of HttpService</a></p>

