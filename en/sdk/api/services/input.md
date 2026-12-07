---
title: InputService
description: The 5 functions of InputService, declared in D2RLPlugin/input.h.
published: true
date: '2026-12-07T01:37:14.230Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:04.848Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/input">Types of input.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/input/result">Result</a> InputService.<a href="/en/sdk/api/services/input/get-binding">getBinding</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/input">ActionHandle</a> action, <a class="d2rl-type" href="/en/sdk/api/types/input/binding-slot">BindingSlot</a> slot, <a class="d2rl-type" href="/en/sdk/api/types/input/binding">Binding*</a> binding ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Reads the current binding in one slot of an action that the plugin registered.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/input/result">Result</a> InputService.<a href="/en/sdk/api/services/input/register-action">registerAction</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/input/action-registration">const ActionRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/input">ActionHandle*</a> action ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Registers a named keyboard action for the local game's Controls menu.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/input/result">Result</a> InputService.<a href="/en/sdk/api/services/input/register-key-listener">registerKeyListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/input/key-listener-registration">const KeyListenerRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/input">KeyListenerHandle*</a> listener ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Registers a listener for key presses and releases on the local client.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/input/result">Result</a> InputService.<a href="/en/sdk/api/services/input/unregister-action">unregisterAction</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/input">ActionHandle</a> action ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Removes an action that the plugin registered.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/input/result">Result</a> InputService.<a href="/en/sdk/api/services/input/unregister-key-listener">unregisterKeyListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/input">KeyListenerHandle</a> listener ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Removes a key listener that the plugin registered.</p>
</div>

