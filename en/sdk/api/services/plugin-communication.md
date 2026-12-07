---
title: PluginCommunicationService
description: >-
  The 6 functions of PluginCommunicationService, declared in
  D2RLPlugin/plugin_communication.h.
published: true
date: '2026-12-07T01:37:26.455Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:19.225Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/plugin-communication">Types of plugin_communication.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/result">Result</a> PluginCommunicationService.<a href="/en/sdk/api/services/plugin-communication/acquire-service">acquireService</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/acquire-service-request">const AcquireServiceRequest*</a> request, <a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/acquired-service">AcquiredService*</a> acquired ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Acquires a function table from another plugin by provider plugin ID and service name.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/result">Result</a> PluginCommunicationService.<a href="/en/sdk/api/services/plugin-communication/publish-event">publishEvent</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/publish-event-request">const PublishEventRequest*</a> request ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Sends an event from the calling plugin to matching subscribers in the same process.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/result">Result</a> PluginCommunicationService.<a href="/en/sdk/api/services/plugin-communication/publish-service">publishService</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/publish-service-request">const PublishServiceRequest*</a> request ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Publishes a named function table for other plugins. The calling plugin is the provider.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/result">Result</a> PluginCommunicationService.<a href="/en/sdk/api/services/plugin-communication/release-service">releaseService</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/plugin-communication">ServiceHandle</a> handle ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Releases a handle from acquireService. Release the handle only after the last call through the table finishes.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/result">Result</a> PluginCommunicationService.<a href="/en/sdk/api/services/plugin-communication/subscribe-event">subscribeEvent</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/event-subscription">const EventSubscription*</a> subscription, <a class="d2rl-type" href="/en/sdk/api/types/plugin-communication">SubscriptionHandle*</a> handle ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Registers a callback for events from a named publisher. The publisher does not have to be loaded yet.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/result">Result</a> PluginCommunicationService.<a href="/en/sdk/api/services/plugin-communication/unsubscribe-event">unsubscribeEvent</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/plugin-communication">SubscriptionHandle</a> handle ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Removes a subscription created by subscribeEvent.</p>
</div>

