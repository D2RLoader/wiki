---
title: ItemInteractionService
description: >-
  The 2 functions of ItemInteractionService, declared in
  D2RLPlugin/item_interactions.h.
published: true
date: '2026-12-07T01:37:16.738Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:07.956Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/item-interactions">Types of item_interactions.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/item-interactions/result">Result</a> ItemInteractionService.<a href="/en/sdk/api/services/item-interaction/register-listener">registerListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/item-interactions/item-interaction-listener">const ItemInteractionListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/item-interactions">ListenerHandle*</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Registers a listener that runs on the UI thread before D2R handles an existing item activation.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/item-interactions/result">Result</a> ItemInteractionService.<a href="/en/sdk/api/services/item-interaction/unregister-listener">unregisterListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/item-interactions">ListenerHandle</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Removes a listener. If its callback is running, waits for it to finish unless that callback makes this call.</p>
</div>

