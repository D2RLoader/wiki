---
title: Http::Response
description: >-
  Holds the transport result and any HTTP response data. D2RLoader fills this
  structure for the response callback.
published: true
date: '2026-12-06T23:08:43.874Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:43.874Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/http.h</span></div>

<p>The response, its header array and strings, and its body are valid only during the callback.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. D2RLoader sets it to ResponseSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Response flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">request</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/http">RequestHandle</a></td><td>The handle that D2RLoader assigned to the request.</td></tr>
<tr><td><span class="d2rl-name">result</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/http/result">Result</a></td><td>The transport result. Success can still have an HTTP error status such as 404.</td></tr>
<tr><td><span class="d2rl-name">statusCode</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The HTTP status code. It is zero if D2RLoader did not obtain both the status and the response headers.</td></tr>
<tr><td><span class="d2rl-name">headerCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of entries in headers.</td></tr>
<tr><td><span class="d2rl-name">bodySize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of bytes in body. This count can include a partial body if the request failed.</td></tr>
<tr><td><span class="d2rl-name">headers</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/http/header">const Header*</a></td><td>The response header array. It is null if headerCount is zero.</td></tr>
<tr><td><span class="d2rl-name">body</span></td><td><span class="d2rl-type">const void*</span></td><td>The response body. It is null if bodySize is zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/http/response-callback">Http::ResponseCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/http">All types of D2RLPlugin/http.h</a></p>

