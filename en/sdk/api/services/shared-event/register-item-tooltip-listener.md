---
title: SharedEventService.registerItemTooltipListener
description: Registers a listener that adds text to a displayed item tooltip.
published: true
date: '2026-12-06T23:08:21.201Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:21.201Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/shared-events/result">Result</a> registerItemTooltipListener( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/shared-events/item-tooltip-listener">const ItemTooltipListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/shared-events">ListenerHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/shared_events.h</span></div>

<p>Choose Description, Attributes, or ActionFooter. Top and Bottom require anchor None and fallback Omit. AboveAnchor and BelowAnchor require a named anchor and work in Description and Attributes. If the named field is missing, fallback selects the top or bottom of the region or omits the text.</p>

<p>On the UI thread, the callback receives an empty buffer for its own text. Write UTF-8 in visual order. The buffer holds at most 65,535 bytes of text plus the final null byte. Set length to the byte count before that null byte. Leave length at zero to add nothing. The buffer is valid only during the callback. Item text starts in neutral white. An inline D2R color marker can change it.</p>

<p>Higher priorities run first. Equal priorities run in registration order. At the same display position, lower slots appear first. Priority and then registration order break ties. D2RLoader removes the listener when the plugin unloads.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/shared-events/item-tooltip-listener">const ItemTooltipListener*</a> listener<br>The settings to copy. Use structSize of at least ItemTooltipListenerSize.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/shared-events">ListenerHandle*</a> handle<br>Receives the listener handle. It must not be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/shared-events/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The listener is registered and handle contains its handle.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>flags is not zero, or the tooltip placement is unsupported.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context, listener, handle, or callback is null, or structSize is too small.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not obtain access to a loading or active plugin for context.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not allocate or save the registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during registration, such as a read or write to invalid memory.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/shared-event">All functions of SharedEventService</a></p>

