---
title: Http::Request
description: >-
  Describes an asynchronous HTTP request. The plugin fills this structure before
  calling send.
published: true
date: '2026-12-06T23:08:43.723Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:43.723Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/http.h</span></div>

<p>D2RLoader copies the URL, headers, and body before send returns. Set reserved to zero.</p>

<p>Use HTTPS, or use HTTP only with localhost, 127.0.0.1, or [::1]. Local HTTP uses no proxy and does not follow redirects. HTTPS can redirect only to HTTPS.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to RequestSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Request flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">method</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/http/method">Method</a></td><td>The HTTP method to use. Set this field to one of the Method values.</td></tr>
<tr><td><span class="d2rl-name">timeoutMs</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The deadline in milliseconds for connecting, sending, and receiving the headers and body after request setup. Zero uses 30,000 milliseconds. The maximum is 2,147,483,647 milliseconds.</td></tr>
<tr><td><span class="d2rl-name">url</span></td><td><span class="d2rl-type">const char*</span></td><td>The URL without credentials, as null-terminated UTF-8. Supply 1 to 8,192 bytes, excluding the null terminator.</td></tr>
<tr><td><span class="d2rl-name">headerCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of entries in headers. Supply at most 128 entries.</td></tr>
<tr><td><span class="d2rl-name">bodySize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of bytes in body. Supply at most 64 MiB.</td></tr>
<tr><td><span class="d2rl-name">headers</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/http/header">const Header*</a></td><td>The request header array. It may be null if headerCount is zero. The total limit is 1 MiB for all names and values, with four bytes per header for the separator and line ending.</td></tr>
<tr><td><span class="d2rl-name">body</span></td><td><span class="d2rl-type">const void*</span></td><td>The request body can contain any bytes. This pointer may be null if bodySize is zero.</td></tr>
<tr><td><span class="d2rl-name">maxResponseSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The maximum response body size in bytes. Zero uses 8 MiB. The maximum is 64 MiB.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for a later SDK release. Keep it zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/http/send">HttpService.send</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/http">All types of D2RLPlugin/http.h</a></p>

