---
title: ItemInteractions::ItemInteractionCallback
description: >-
  Receives an item activation before normal handling. D2RLoader calls listeners
  from the highest priority to the lowest, and listeners with the same priority
  in registration order.
published: true
date: '2026-12-07T01:01:53.156Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:56.292Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/item-interactions/decision">Decision</a> ItemInteractions::ItemInteractionCallback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/item-interactions/item-interaction-event">const ItemInteractionEvent*</a> event, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Called on the UI thread</span><span>D2RLoader</span><span>API v0.2.0</span><span>D2RLPlugin/item_interactions.h</span></div>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the listener. It cannot be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/item-interactions/item-interaction-event">const ItemInteractionEvent*</a> event<br>The activation event. It cannot be null and is valid only during the call.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer supplied in ItemInteractionListener. It may be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/item-interactions/decision">Decision</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Continue</span></td><td>D2RLoader tries later matching listeners and allows normal handling if none consume the event.</td></tr>
<tr><td><span class="d2rl-type">Consume</span></td><td>D2RLoader skips later listeners and normal handling of the activation.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/item-interactions/item-interaction-listener">ItemInteractions::ItemInteractionListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item-interactions">All types of D2RLPlugin/item_interactions.h</a></p>

