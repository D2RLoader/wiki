---
title: PluginCommunicationService.publishService
description: >-
  Publishes a named function table for other plugins. The calling plugin is the
  provider.
published: true
date: '2026-12-06T23:08:19.656Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:19.656Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/result">Result</a> publishService( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/publish-service-request">const PublishServiceRequest*</a> request )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/plugin_communication.h</span></div>

<p>Other plugins can use the same name for their own services. A service published during loading becomes available when the provider becomes active. Keep the table valid until the provider unloads.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The provider plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/publish-service-request">const PublishServiceRequest*</a> request<br>The publication request. Set structSize to at least PublishServiceRequestRequiredSize and flags to zero. Use a null-terminated name of 1 to 127 bytes. Use lowercase letters or digits, with periods, underscores, or hyphens only between letters or digits. Set a nonzero version and table size in bytes. The request and table pointers must not be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader registered the table.</td></tr>
<tr><td><span class="d2rl-type">AlreadyPublished</span></td><td>The provider already has a service with this name that is loading or active.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>An argument or the provider plugin ID is not valid, or D2RLoader caught a fault.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get access to a loading or active provider.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not prepare or store the publication.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/plugin-communication">All functions of PluginCommunicationService</a></p>

