---
title: PluginCommunicationService.publishEvent
description: >-
  Sends an event from the calling plugin to matching subscribers in the same
  process.
published: true
date: '2026-12-07T01:37:26.709Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:19.520Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/result">Result</a> publishEvent( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/publish-event-request">const PublishEventRequest*</a> request )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>After load</span><span>API v0.3.0</span><span>D2RLPlugin/plugin_communication.h</span></div>

<p>D2RLoader copies the data, then calls the subscribers on the calling thread before the function returns. The event view and its pointers are valid only during the callback. A fault in one callback does not stop delivery to the other subscribers.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The publisher plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/publish-event-request">const PublishEventRequest*</a> request<br>The event request. It must not be null. Set structSize to at least PublishEventRequestRequiredSize and flags to zero. Use a null-terminated name of 1 to 127 bytes. Use lowercase letters or digits, with periods, underscores, or hyphens only between letters or digits. Set a nonzero event version. The data size is in bytes and must not exceed 1,048,576. data can be null only when the size is zero.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader finished dispatch without a reported fault or depth limit, even if no callback ran.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>A subscriber callback faulted. D2RLoader tries to stop callbacks for that plugin.</td></tr>
<tr><td><span class="d2rl-type">LimitExceeded</span></td><td>D2RLoader skipped a callback because 64 callbacks were already nested on this thread.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>An argument or the publisher plugin ID is not valid, or the loader caught a fault outside a subscriber callback.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get access to an active publisher.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not prepare or dispatch the event.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/plugin-communication">All functions of PluginCommunicationService</a></p>

