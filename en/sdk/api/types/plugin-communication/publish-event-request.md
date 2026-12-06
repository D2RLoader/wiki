---
title: PluginCommunication::PublishEventRequest
description: >-
  Describes an event to send to plugins in the same process. The publishing
  plugin fills this request.
published: true
date: '2026-12-06T23:09:13.092Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:13.092Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/plugin_communication.h</span></div>

<p>D2RLoader copies the data before callbacks begin. Each callback receives an EventView of that copy.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to PublishEventRequestSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Event publication flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">name</span></td><td><span class="d2rl-type">const char*</span></td><td>The event name within the publishing plugin. Supply 1 to 127 bytes followed by a null terminator. Use lowercase ASCII letters or digits. Put periods, underscores, or hyphens only between letters or digits.</td></tr>
<tr><td><span class="d2rl-name">eventVersion</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The version of the event data. Set a nonzero value that subscribers can compare with their minimumVersion.</td></tr>
<tr><td><span class="d2rl-name">dataSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of bytes to copy from data. Supply at most 1 MiB. Use zero for an event without data.</td></tr>
<tr><td><span class="d2rl-name">data</span></td><td><span class="d2rl-type">const void*</span></td><td>The bytes to send with the event. This pointer can be null only when dataSize is zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/plugin-communication/publish-event">PluginCommunicationService.publishEvent</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/plugin-communication">All types of D2RLPlugin/plugin_communication.h</a></p>

