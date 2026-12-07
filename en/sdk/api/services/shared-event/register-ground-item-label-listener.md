---
title: SharedEventService.registerGroundItemLabelListener
description: Registers a listener that edits the name or color on a ground item label.
published: true
date: '2026-12-07T01:37:27.958Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:20.910Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/shared-events/result">Result</a> registerGroundItemLabelListener( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/shared-events/ground-item-label-listener">const GroundItemLabelListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/shared-events">ListenerHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Any thread</span><span>Any time</span><span>API v0.5.0</span><span>D2RLPlugin/shared_events.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasSharedEventServiceField(service, SharedEventServiceGroundItemLabelFieldEnd)</code> is true.</p>

<p>On the UI thread, before D2R measures the label, the callback receives the localized name without its outer color marker, the quality, the ethereal flag, the actual socket count, and the palette index. The item handle belongs to the receiving plugin. The edit does not change loot filtering or inventory names.</p>

<p>Write null-terminated UTF-8 to replacement. Set replacementLength to the byte count before the final null byte. replacementCapacity includes that byte. Leave replacementLength at zero to keep the name. To change only the color, set palette to a value from 0 to 38. The retained name must be valid UTF-8 and fit, including its final null byte. The text and replacement pointers are valid only during the callback.</p>

<p>Higher priorities run first. Equal priorities run in registration order. Each listener sees the preceding valid edit. A fault or invalid edit keeps the preceding text and color. D2RLoader removes the listener when the plugin unloads.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/shared-events/ground-item-label-listener">const GroundItemLabelListener*</a> listener<br>The settings to copy. Use structSize of at least GroundItemLabelListenerSize.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/shared-events">ListenerHandle*</a> handle<br>Receives the listener handle. It must not be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/shared-events/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The listener is registered and handle contains its handle.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>flags or reserved is not zero.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context, listener, handle, or callback is null, or structSize is too small.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not obtain access to a loading or active plugin for context.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not allocate or save the registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader could not read listener or write to handle because of a fault.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/shared-event">All functions of SharedEventService</a></p>

