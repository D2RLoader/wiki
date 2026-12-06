---
title: PluginCommunication::PublishServiceRequest
description: >-
  Describes a service table that a plugin wants to publish. The calling plugin
  fills this request and owns the table.
published: true
date: '2026-12-06T23:09:13.227Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:13.227Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/plugin_communication.h</span></div>

<p>D2RLoader uses the calling plugin as the provider. Other providers can publish their own tables with the same name. If the provider publishes during loading, consumers can acquire the table only after the provider becomes active.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to PublishServiceRequestSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Publication flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">name</span></td><td><span class="d2rl-type">const char*</span></td><td>The service name within the provider plugin. Supply 1 to 127 bytes followed by a null terminator. Use lowercase ASCII letters or digits. Put periods, underscores, or hyphens only between letters or digits.</td></tr>
<tr><td><span class="d2rl-name">serviceVersion</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The version of the table that this plugin provides. Set this field to a nonzero value.</td></tr>
<tr><td><span class="d2rl-name">tableSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of the published table in bytes. Set this field to a nonzero value.</td></tr>
<tr><td><span class="d2rl-name">table</span></td><td><span class="d2rl-type">const void*</span></td><td>The function table to publish. It must not be null and must remain valid until the provider unloads.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/plugin-communication/publish-service">PluginCommunicationService.publishService</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/plugin-communication">All types of D2RLPlugin/plugin_communication.h</a></p>

