---
title: ItemInteractionService.unregisterListener
description: >-
  Removes a listener. If its callback is running, waits for it to finish unless
  that callback makes this call.
published: true
date: '2026-12-06T23:08:08.249Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:08.249Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/item-interactions/result">Result</a> unregisterListener( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/item-interactions">ListenerHandle</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item_interactions.h</span></div>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that owns the listener. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/item-interactions">ListenerHandle</a> handle<br>The listener handle from registerListener. It must not be InvalidHandle.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/item-interactions/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader removed the listener.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No listener has this handle.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The listener belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null or handle is InvalidHandle.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not acquire access to a loading, active, faulted, or closing plugin for this context.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/item-interaction">All functions of ItemInteractionService</a></p>

