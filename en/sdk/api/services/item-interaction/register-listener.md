---
title: ItemInteractionService.registerListener
description: >-
  Registers a listener that runs on the UI thread before D2R handles an existing
  item activation.
published: true
date: '2026-12-06T23:08:08.096Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:08.096Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/item-interactions/result">Result</a> registerListener( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/item-interactions/item-interaction-listener">const ItemInteractionListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/item-interactions">ListenerHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item_interactions.h</span></div>

<p>Higher priorities run first. Listeners with the same priority run in registration order. Return Continue to let the action proceed. Return Consume to stop later listeners and the normal D2R action.</p>

<p>A zero or omitted containerMask selects inventory, Cube, personal stash, and custom pages. A nonzero mask selects only the containers in that mask. Before requesting shared stash or belt, check that the service table contains supportedContainerMask and that it reports the requested bits.</p>

<p>Vendor, trade, corpse, ground, equipment, and cursor interactions do not produce these events.</p>

<p>The event gives the receiving plugin its own player and item handles. D2RLoader starts a listener registered during loading when the plugin becomes active. D2RLoader removes the listener when the plugin unloads.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/item-interactions/item-interaction-listener">const ItemInteractionListener*</a> listener<br>The listener settings. The pointer must not be null. Set structSize to at least 32 bytes.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/item-interactions">ListenerHandle*</a> handle<br>Receives the listener handle. The pointer must not be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/item-interactions/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>handle has the new listener handle.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>flags, reserved, or reserved2 is not zero, or containerMask contains an unsupported bit.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>listener, its callback, or handle is null, or structSize is less than 32 bytes.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>context is null, or D2RLoader could not acquire access to a loading or active plugin for this context.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader caught an exception while it created or saved the registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during registration, for example while reading or writing a pointer.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/item-interaction">All functions of ItemInteractionService</a></p>

