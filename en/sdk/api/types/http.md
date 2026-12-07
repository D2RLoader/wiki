---
title: Types of http.h
description: 'The types of D2RLPlugin/http.h: 3 structs, 2 enums, 1 callback type, 1 handle.'
published: true
date: '2026-12-07T01:37:46.803Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:43.272Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/http/header">Http::Header</a></td><td>Holds the name and value of one HTTP header as null-terminated UTF-8 strings.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/http/request">Http::Request</a></td><td>Describes an asynchronous HTTP request. The plugin fills this structure before calling send.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/http/response">Http::Response</a></td><td>Holds the transport result and any HTTP response data. D2RLoader fills this structure for the response callback.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Enums</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/http/method">Http::Method</a></td><td>Selects the HTTP method for a request.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/http/result">Http::Result</a></td><td>Reports the outcome of send, cancel, or the request itself. The request outcome is separate from the HTTP status code.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Callback types</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/http/response-callback">Http::ResponseCallback</a></td><td>Receives the final result of a request. D2RLoader calls it at most once for each accepted request.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Handles</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Http::RequestHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a request that D2RLoader accepted. Use the handle from send to cancel the request or match its response. A value of InvalidRequestHandle does not identify a request.</td><td>0.2.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

