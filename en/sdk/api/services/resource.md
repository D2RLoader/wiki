---
title: ResourceService
description: The 3 functions of ResourceService, declared in D2RLPlugin/resources.h.
published: true
date: '2026-12-07T01:00:08.092Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:20.191Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/resources">Types of resources.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/resources/result">Result</a> ResourceService.<a href="/en/sdk/api/services/resource/get-registration-info">getRegistrationInfo</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/resources">RegistrationHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/resources/registration-info">RegistrationInfo*</a> info ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Reads the state and metadata of a registration owned by the calling plugin.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/resources/result">Result</a> ResourceService.<a href="/en/sdk/api/services/resource/register-resource">registerResource</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/resources/resource-registration">const ResourceRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/resources">RegistrationHandle*</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Registers a file from memory at a virtual path. D2RLoader copies the path and bytes before the call returns.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/resources/result">Result</a> ResourceService.<a href="/en/sdk/api/services/resource/unregister-resource">unregisterResource</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/resources">RegistrationHandle</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Removes a resource that the calling plugin registered. The handle is no longer valid after removal.</p>
</div>

