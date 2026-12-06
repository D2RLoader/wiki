---
title: PluginCommunication::AcquiredService
description: >-
  Holds a service table acquired from another plugin. D2RLoader fills this
  structure after the consumer sets structSize.
published: true
date: '2026-12-06T23:09:12.360Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:12.360Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/plugin_communication.h</span></div>

<p>Keep the handle until the last call through the table finishes. While the handle is held, the consumer unloads before the provider. Releasing the handle removes that unload dependency for this acquisition.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to AcquiredServiceSize before calling acquireService.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Flags for the acquired table. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">handle</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication">ServiceHandle</a></td><td>The handle for this acquisition. Pass it to releaseService when the consumer no longer uses the table.</td></tr>
<tr><td><span class="d2rl-name">table</span></td><td><span class="d2rl-type">const void*</span></td><td>The provider's function table. D2RLoader returns the same pointer that the provider published.</td></tr>
<tr><td><span class="d2rl-name">serviceVersion</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The table version that the provider published.</td></tr>
<tr><td><span class="d2rl-name">tableSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes that the provider published for this table.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/plugin-communication/acquire-service">PluginCommunicationService.acquireService</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/plugin-communication">All types of D2RLPlugin/plugin_communication.h</a></p>

