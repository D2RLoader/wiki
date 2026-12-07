---
title: Types of plugin_communication.h
description: >-
  The types of D2RLPlugin/plugin_communication.h: 7 structs, 1 enum, 1 callback
  type, 2 handles.
published: true
date: '2026-12-07T01:02:45.146Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:12.200Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/plugin-communication/acquired-service">PluginCommunication::AcquiredService</a></td><td>Holds a service table acquired from another plugin. D2RLoader fills this structure after the consumer sets structSize.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/plugin-communication/acquire-service-request">PluginCommunication::AcquireServiceRequest</a></td><td>Selects a service table to acquire. The consumer plugin fills this request.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/plugin-communication/event-subscription">PluginCommunication::EventSubscription</a></td><td>Selects which events a callback receives. The subscribing plugin fills this request.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/plugin-communication/event-view">PluginCommunication::EventView</a></td><td>Holds a published event and its copied data. D2RLoader fills this structure for the subscriber callback.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/plugin-communication/publish-event-request">PluginCommunication::PublishEventRequest</a></td><td>Describes an event to send to plugins in the same process. The publishing plugin fills this request.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/plugin-communication/publish-service-request">PluginCommunication::PublishServiceRequest</a></td><td>Describes a service table that a plugin wants to publish. The calling plugin fills this request and owns the table.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/plugin-communication/service-lease">PluginCommunication::ServiceLease</a></td><td>Holds a typed service table and owns its acquisition handle. The SDK fills this lease on a successful Acquire call.</td><td>0.3.0</td></tr>
</tbody></table>

<h2>Enums</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/plugin-communication/result">PluginCommunication::Result</a></td><td>Reports the result of a PluginCommunicationService operation.</td><td>0.3.0</td></tr>
</tbody></table>

<h2>Callback types</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/plugin-communication/event-callback">PluginCommunication::EventCallback</a></td><td>Receives a matching event while the subscriber plugin is active. D2RLoader calls it before publishEvent returns.</td><td>0.3.0</td></tr>
</tbody></table>

<h2>Handles</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">PluginCommunication::ServiceHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a service table acquisition that D2RLoader created for a consumer plugin. Keep it until the last call through the table finishes. InvalidServiceHandle does not identify an acquisition.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-type">PluginCommunication::SubscriptionHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies an event subscription that D2RLoader created for a subscriber plugin. Pass it with that plugin's context to unsubscribeEvent. InvalidSubscriptionHandle does not identify a subscription.</td><td>0.3.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

