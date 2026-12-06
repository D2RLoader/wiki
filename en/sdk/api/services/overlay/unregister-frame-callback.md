---
title: OverlayService.unregisterFrameCallback
description: >-
  Removes a frame callback. This call waits for a running callback to finish
  unless the callback removes itself.
published: true
date: '2026-12-06T23:08:17.411Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:17.411Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> unregisterFrameCallback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/overlay">CallbackHandle</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/overlay.h</span></div>

<p>The plugin can remove a callback while it loads, while it is active, or during cleanup.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/overlay">CallbackHandle</a> handle<br>The callback handle that registerFrameCallback returned.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader removed the callback registration.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>D2RLoader has no registration with this handle.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The registration belongs to a different plugin instance.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null or handle is InvalidCallbackHandle.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not acquire cleanup access to the plugin.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader encountered an exception while removing the callback or waiting for it to finish.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a structured exception during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/overlay">All functions of OverlayService</a></p>

