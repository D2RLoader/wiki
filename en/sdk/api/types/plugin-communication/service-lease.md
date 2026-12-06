---
title: PluginCommunication::ServiceLease
description: >-
  Holds a typed service table and owns its acquisition handle. The SDK fills
  this lease on a successful Acquire call.
published: true
date: '2026-12-06T23:09:13.526Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:13.526Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/plugin_communication.h</span></div>

<p>The lease can move but cannot be copied. Reset and destruction attempt to release the handle. Keep the lease until the last call through the table finishes.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">context</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a></td><td>The consumer plugin context used to release the handle, or null when empty.</td></tr>
<tr><td><span class="d2rl-name">service</span></td><td><span class="d2rl-type">const PluginCommunicationService*</span></td><td>The SDK service used to release the acquisition, or null when empty.</td></tr>
<tr><td><span class="d2rl-name">handle</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication">ServiceHandle</a></td><td>The owned acquisition handle, or InvalidServiceHandle when empty.</td></tr>
<tr><td><span class="d2rl-name">table</span></td><td><span class="d2rl-type">const Table*</span></td><td>The acquired table as a pointer to Table, or null when empty.</td></tr>
<tr><td><span class="d2rl-name">serviceVersion</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The provider's table version, or zero when empty.</td></tr>
<tr><td><span class="d2rl-name">tableSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The acquired table size in bytes, or zero when empty.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/plugin-communication">All types of D2RLPlugin/plugin_communication.h</a></p>

