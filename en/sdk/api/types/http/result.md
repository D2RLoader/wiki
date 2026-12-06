---
title: Http::Result
description: >-
  Reports the outcome of send, cancel, or the request itself. The request
  outcome is separate from the HTTP status code.
published: true
date: '2026-12-06T23:08:44.171Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:44.171Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/http.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>Send accepted the request, or cancel stopped it. In a response, the request completed without a transport error.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>A required argument is missing or an input fails validation.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>2</td><td>The request has nonzero flags or reserved fields, or D2RLoader cannot parse or accept the URL.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>3</td><td>D2RLoader encountered an internal error, could not allocate memory, or could not prepare the runtime.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>4</td><td>The handle is unknown, or the request already finished or was canceled.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>5</td><td>Send reached a request limit or could not reserve the initial response budget. For cancel, the result is final and callback work is pending or running.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>6</td><td>D2RLoader could not obtain access for the plugin, or the plugin is not active when it calls send.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>7</td><td>The handle belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>8</td><td>D2RLoader caught a fault during send or cancel, for example while reading input or writing the handle.</td></tr>
<tr><td><span class="d2rl-type">Timeout</span></td><td>9</td><td>WinHTTP reported a timeout, or the request deadline expired.</td></tr>
<tr><td><span class="d2rl-type">NetworkError</span></td><td>10</td><td>WinHTTP reported an error other than a timeout or TLS error, or D2RLoader rejected the response headers.</td></tr>
<tr><td><span class="d2rl-type">TlsError</span></td><td>11</td><td>WinHTTP reported a TLS or certificate error.</td></tr>
<tr><td><span class="d2rl-type">ResponseTooLarge</span></td><td>12</td><td>The response body exceeded maxResponseSize. The response contains the bytes that fit within that limit.</td></tr>
<tr><td><span class="d2rl-type">BudgetExhausted</span></td><td>13</td><td>The response buffer could not grow within its budget. The response contains the bytes that fit in the existing buffer. <span class="d2rl-since">Since SDK 0.4.0</span></td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/http/cancel">HttpService.cancel</a></li>
<li><a href="/en/sdk/api/services/http/send">HttpService.send</a></li>
<li><a href="/en/sdk/api/types/http/response">Http::Response</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/http">All types of D2RLPlugin/http.h</a></p>

