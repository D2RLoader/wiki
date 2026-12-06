---
title: PluginCommunication::EventCallback
description: >-
  Receives a matching event while the subscriber plugin is active. D2RLoader
  calls it before publishEvent returns.
published: true
date: '2026-12-06T23:09:12.651Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:12.651Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> PluginCommunication::EventCallback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/event-view">const EventView*</a> event, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Called on the calling thread</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/plugin_communication.h</span></div>

<p>If two threads publish matching events at the same time, they can call the same callback at the same time.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that subscribed to the event.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/event-view">const EventView*</a> event<br>The event view. The view, its strings, and its data are valid only during the callback.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer the subscriber supplied when it registered. It can be null.</div></div>
</div>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/plugin-communication/event-subscription">PluginCommunication::EventSubscription</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/plugin-communication">All types of D2RLPlugin/plugin_communication.h</a></p>

