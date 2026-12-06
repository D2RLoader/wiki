---
title: PluginCommunication::EventView
description: >-
  Holds a published event and its copied data. D2RLoader fills this structure
  for the subscriber callback.
published: true
date: '2026-12-06T23:09:12.955Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:12.955Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/plugin_communication.h</span></div>

<p>The view, its strings, and its data are valid only during the callback.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. D2RLoader sets it to EventViewSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Flags for the delivered event. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">publisherPluginId</span></td><td><span class="d2rl-type">const char*</span></td><td>The null-terminated ID of the plugin that called publishEvent.</td></tr>
<tr><td><span class="d2rl-name">name</span></td><td><span class="d2rl-type">const char*</span></td><td>The null-terminated name that the publisher supplied for this event.</td></tr>
<tr><td><span class="d2rl-name">eventVersion</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The version that the publisher supplied for the event data.</td></tr>
<tr><td><span class="d2rl-name">dataSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of bytes in the copied event data.</td></tr>
<tr><td><span class="d2rl-name">data</span></td><td><span class="d2rl-type">const void*</span></td><td>The copy of the published event data. It is null when dataSize is zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/plugin-communication/event-callback">PluginCommunication::EventCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/plugin-communication">All types of D2RLPlugin/plugin_communication.h</a></p>

