---
title: Http::Header
description: Holds the name and value of one HTTP header as null-terminated UTF-8 strings.
published: true
date: '2026-12-06T23:08:43.422Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:43.422Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/http.h</span></div>

<p>The plugin supplies request headers. D2RLoader copies their strings before send returns. D2RLoader supplies response headers. Their strings are valid only during the response callback.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">name</span></td><td><span class="d2rl-type">const char*</span></td><td>The header name. A request name must be an HTTP token of 1 to 256 bytes, excluding the null terminator.</td></tr>
<tr><td><span class="d2rl-name">value</span></td><td><span class="d2rl-type">const char*</span></td><td>The header value. A request value can contain 0 to 16,384 bytes, excluding the null terminator. It cannot contain CR or LF in a request.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/http/request">Http::Request</a></li>
<li><a href="/en/sdk/api/types/http/response">Http::Response</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/http">All types of D2RLPlugin/http.h</a></p>

