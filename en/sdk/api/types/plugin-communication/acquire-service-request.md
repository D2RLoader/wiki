---
title: PluginCommunication::AcquireServiceRequest
description: Selects a service table to acquire. The consumer plugin fills this request.
published: true
date: '2026-12-06T23:09:12.512Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:12.512Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/plugin_communication.h</span></div>

<p>A higher version must still support older callers. Add new fields at the end of the table. Use a new service name for a change that breaks compatibility.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to AcquireServiceRequestSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Acquisition flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">providerPluginId</span></td><td><span class="d2rl-type">const char*</span></td><td>The ID of the plugin that published the service. Supply 1 to 127 bytes followed by a null terminator. Use lowercase ASCII letters or digits. Put periods, underscores, or hyphens only between letters or digits.</td></tr>
<tr><td><span class="d2rl-name">name</span></td><td><span class="d2rl-type">const char*</span></td><td>The published name of the service within that plugin. It follows the same format as providerPluginId.</td></tr>
<tr><td><span class="d2rl-name">minimumVersion</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The lowest table version the consumer accepts. Set this field to a nonzero value.</td></tr>
<tr><td><span class="d2rl-name">minimumTableSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The smallest table size in bytes that the consumer can use. Set this field to a nonzero value.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/plugin-communication/acquire-service">PluginCommunicationService.acquireService</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/plugin-communication">All types of D2RLPlugin/plugin_communication.h</a></p>

