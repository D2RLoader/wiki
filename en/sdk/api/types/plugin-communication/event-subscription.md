---
title: PluginCommunication::EventSubscription
description: >-
  Selects which events a callback receives. The subscribing plugin fills this
  request.
published: true
date: '2026-12-06T23:09:12.813Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:12.813Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/plugin_communication.h</span></div>

<p>A plugin can subscribe before the publisher loads. The callback runs on the thread that calls publishEvent.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to EventSubscriptionSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Subscription flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">publisherPluginId</span></td><td><span class="d2rl-type">const char*</span></td><td>The ID of the plugin whose events this subscription receives. Supply 1 to 127 bytes and a null terminator. Use lowercase ASCII letters or digits. Put periods, underscores, or hyphens only between letters or digits.</td></tr>
<tr><td><span class="d2rl-name">name</span></td><td><span class="d2rl-type">const char*</span></td><td>The name of the event to receive. It follows the same format as publisherPluginId.</td></tr>
<tr><td><span class="d2rl-name">minimumVersion</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The lowest event version that the callback accepts. Set this field to a nonzero value.</td></tr>
<tr><td><span class="d2rl-name">minimumDataSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The smallest event payload in bytes that the callback accepts. Zero also accepts events without data.</td></tr>
<tr><td><span class="d2rl-name">callback</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/event-callback">EventCallback</a></td><td>The function to call for a matching event. It must not be null.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>A plugin pointer that D2RLoader passes unchanged to the callback. It can be null.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/plugin-communication/subscribe-event">PluginCommunicationService.subscribeEvent</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/plugin-communication">All types of D2RLPlugin/plugin_communication.h</a></p>

