---
title: Types of resources.h
description: 'The types of D2RLPlugin/resources.h: 2 structs, 2 enums, 1 handle.'
published: true
date: '2026-12-07T01:38:11.120Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:13.731Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/resources/registration-info">Resources::RegistrationInfo</a></td><td>Holds read-only metadata for one resource registration. D2RLoader fills it for the plugin that owns the handle.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/resources/resource-registration">Resources::ResourceRegistration</a></td><td>Describes a file to register from memory. The plugin fills this structure before calling registerResource.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Enums</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/resources/registration-state">Resources::RegistrationState</a></td><td>Describes the lifetime of a resource registration. D2RLoader reports the state in RegistrationInfo.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/resources/result">Resources::Result</a></td><td>Reports the outcome of a ResourceService call. D2RLoader returns one of these values.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Handles</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Resources::RegistrationHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a resource registration. D2RLoader assigns it when registration succeeds. InvalidHandle does not identify a registration. Only the plugin instance that registered the resource can use its handle to inspect or remove the registration. D2RLoader removes the registration when that instance unloads.</td><td>0.2.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

