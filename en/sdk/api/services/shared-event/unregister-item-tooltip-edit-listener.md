---
title: SharedEventService.unregisterItemTooltipEditListener
description: Removes a listener that edits existing item tooltip text.
published: true
date: '2026-12-07T01:37:28.571Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:21.643Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/shared-events/result">Result</a> unregisterItemTooltipEditListener( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/shared-events">ListenerHandle</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>API v0.5.0</span><span>D2RLPlugin/shared_events.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasSharedEventServiceField(service, SharedEventServiceItemTooltipEditFieldEnd)</code> is true.</p>

<p>A listener can remove itself. Otherwise this call waits for any running callback of that listener to finish.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The owning plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/shared-events">ListenerHandle</a> handle<br>The handle from registerItemTooltipEditListener.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/shared-events/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The listener is removed.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No item tooltip editor has this handle.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>Another plugin owns the listener.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null or handle is InvalidHandle.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not obtain cleanup access for context.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/shared-event">All functions of SharedEventService</a></p>

