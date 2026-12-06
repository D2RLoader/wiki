---
title: ResourceService.registerResource
description: >-
  Registers a file from memory at a virtual path. D2RLoader copies the path and
  bytes before the call returns.
published: true
date: '2026-12-06T23:08:20.487Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:20.487Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/resources/result">Result</a> registerResource( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/resources/resource-registration">const ResourceRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/resources">RegistrationHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/resources.h</span></div>

<p>Use a null-terminated path of at most 512 printable ASCII characters. Start with data/ and use forward slashes. Include d2rloader/ followed by the plugin ID and the file path, or use the plugin's panel layout namespace under data/global/ui/layouts/. Do not use empty path segments, . or .. segments, or the characters colon, asterisk, question mark, double quote, less than, greater than, or vertical bar.</p>

<p>A resource registered during plugin load starts as Staged. It becomes Active when D2RLoader commits the plugin's resources. A new resource is immediately Active if the plugin already has an active resource record. If the plugin finishes loading without a resource record, later registrations stay Staged.</p>

<p>An active registration takes the place of the same file in the plugin's companion MPQ. The active mod can still override the file. D2RLoader removes remaining registrations when the plugin unloads.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It cannot be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/resources/resource-registration">const ResourceRegistration*</a> registration<br>The file description. It cannot be null. Set structSize to ResourceRegistrationSize and flags to zero. byteCount is in bytes. bytes can be null only if byteCount is zero.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/resources">RegistrationHandle*</a> handle<br>Receives the registration handle. It cannot be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/resources/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>handle has the new registration handle.</td></tr>
<tr><td><span class="d2rl-type">TooLarge</span></td><td>The file exceeds 64 MiB, or the plugin would have more than 256 MiB registered at once.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>The path is already registered in the same load scope, the owner's resource record is closing or conflicts with another record, or D2RLoader could not refresh the strings for an active registration.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>registration.flags is not zero.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context, registration, handle, or registration.path is null, structSize is smaller than ResourceRegistrationRequiredSize, or the path is invalid or outside the plugin's namespace.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not acquire access to the plugin in its Loading or Active phase.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>A C++ exception prevented the registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>bytes is null for a nonempty file, or D2RLoader caught a fault during the call, for example while reading the input or writing the handle.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/resource">All functions of ResourceService</a></p>

