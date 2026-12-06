---
title: PluginCommunicationService.acquireService
description: >-
  Acquires a function table from another plugin by provider plugin ID and
  service name.
published: true
date: '2026-12-06T23:08:19.367Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:19.367Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/result">Result</a> acquireService( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/acquire-service-request">const AcquireServiceRequest*</a> request, <a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/acquired-service">AcquiredService*</a> acquired )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/plugin_communication.h</span></div>

<p>Keep the handle until the last call through the table finishes. Providers must keep higher versions compatible with older callers. Add fields at the end and use a new name for a breaking change.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The consumer plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/acquire-service-request">const AcquireServiceRequest*</a> request<br>The acquisition request. It must not be null. Set structSize to at least AcquireServiceRequestRequiredSize and flags to zero. Use null-terminated names of 1 to 127 bytes for the provider ID and the service name. Use lowercase letters or digits, with periods, underscores, or hyphens only between letters or digits. Set a nonzero minimum version and minimum table size in bytes.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/acquired-service">AcquiredService*</a> acquired<br>Receives the handle, table pointer, version, and table size in bytes. It must not be null and must be readable and writable. Set structSize to at least AcquiredServiceRequiredSize before the call.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>acquired contains the table and its handle.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No active publication matches the provider ID and service name.</td></tr>
<tr><td><span class="d2rl-type">UnsupportedVersion</span></td><td>The published version is below minimumVersion.</td></tr>
<tr><td><span class="d2rl-type">TableTooSmall</span></td><td>The published table size in bytes is below minimumTableSize.</td></tr>
<tr><td><span class="d2rl-type">DependencyCycle</span></td><td>The consumer would depend on itself, directly or indirectly, or the cycle check failed.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>An argument is not valid, including the output buffer, or D2RLoader caught a fault.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get access to a loading or active consumer.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not prepare or store the acquisition.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/plugin-communication">All functions of PluginCommunicationService</a></p>

