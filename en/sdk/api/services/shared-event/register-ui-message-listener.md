---
title: SharedEventService.registerUiMessageListener
description: Registers a listener for UI messages before normal panel handling.
published: true
date: '2026-12-06T23:08:21.348Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:21.348Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/shared-events/result">Result</a> registerUiMessageListener( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/shared-events/ui-message-listener">const UiMessageListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/shared-events">ListenerHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/shared_events.h</span></div>

<p>On the UI thread, the callback receives copies of target, command, and any available text. If no text is available, text is null. The strings are valid only during the callback. CharacterCreate:Create reports Hardcore or Softcore if D2RLoader can read the selection. Other messages report Unknown.</p>

<p>The listener can receive messages for plugin targets before D2R discards an unknown target. Returning Consume stops the remaining listeners and normal panel handling. Higher priorities run first. Equal priorities run in registration order. D2RLoader removes the listener when the plugin unloads.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/shared-events/ui-message-listener">const UiMessageListener*</a> listener<br>The settings to copy. Use structSize of at least UiMessageListenerSize.</div></div>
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
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during registration, such as a read or write to invalid memory.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/shared-event">All functions of SharedEventService</a></p>

