---
title: InputService.registerKeyListener
description: Registers a listener for key presses and releases on the local client.
published: true
date: '2026-12-07T01:37:14.574Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:05.283Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/input/result">Result</a> registerKeyListener( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/input/key-listener-registration">const KeyListenerRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/input">KeyListenerHandle*</a> listener )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Any thread</span><span>Load only</span><span>API v0.4.0</span><span>D2RLPlugin/input.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasInputServiceField(service, InputServiceRegisterKeyListenerFieldEnd)</code> is true.</p>

<p>The listener becomes active when the plugin finishes loading. On the key-down path, listeners run before plugin actions and D2R key bindings. Return Block to stop later listeners and consume the event on the listener path. Blocking a key-up event does not stop releases for plugin actions that were already pressed. A separate key-up path can release pressed plugin actions and call the native key-up handler without the listeners.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/input/key-listener-registration">const KeyListenerRegistration*</a> registration<br>A nonnull listener description. Set structSize to KeyListenerRegistrationSize. Supply a callback. userData may be null.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/input">KeyListenerHandle*</a> listener<br>A writable handle pointer. D2RLoader writes InvalidKeyListenerHandle before validation.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/input/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>listener has the new handle.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>flags is not zero.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>A required pointer is null or structSize is less than KeyListenerRegistrationRequiredSize.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The plugin is already active.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not grant access to the plugin context for registration.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>An exception prevented D2RLoader from storing the listener.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a structured exception, for example when it read or wrote plugin memory. If the final write of the handle fails, the listener remains registered.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/input">All functions of InputService</a></p>

