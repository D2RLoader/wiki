---
title: PluginCommunicationService.subscribeEvent
description: >-
  Registers a callback for events from a named publisher. The publisher does not
  have to be loaded yet.
published: true
date: '2026-12-06T23:08:19.918Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:19.918Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/result">Result</a> subscribeEvent( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/event-subscription">const EventSubscription*</a> subscription, <a class="d2rl-type" href="/en/sdk/api/types/plugin-communication">SubscriptionHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/plugin_communication.h</span></div>

<p>The subscriber must be active before its callback can run. The callback runs on the thread that calls publishEvent. It receives events with the requested name and at least the requested version and data size.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The subscriber plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/event-subscription">const EventSubscription*</a> subscription<br>The subscription request. It must not be null. Set structSize to at least EventSubscriptionRequiredSize and flags to zero. Use null-terminated publisher ID and event name strings of 1 to 127 bytes. Use lowercase letters or digits, with periods, underscores, or hyphens only between letters or digits. Set a nonzero minimum version and a minimum data size in bytes. callback must not be null. userData passes to the callback and can be null.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication">SubscriptionHandle*</a> handle<br>A writable location that receives the subscription handle. It must not be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>handle contains the subscription handle.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>An argument or a field of the subscription is not valid, or D2RLoader caught a fault.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get access to a loading or active subscriber.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not prepare or store the subscription.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/plugin-communication">All functions of PluginCommunicationService</a></p>

