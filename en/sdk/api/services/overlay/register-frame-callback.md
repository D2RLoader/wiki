---
title: OverlayService.registerFrameCallback
description: Registers a frame callback that draws after the normal game UI.
published: true
date: '2026-12-06T23:08:17.271Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:17.271Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> registerFrameCallback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/overlay/callback-registration">const CallbackRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/overlay">CallbackHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Any thread</span><span>Load only</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/overlay.h</span></div>

<p>Register while the plugin loads. The callback runs on the render thread after the plugin becomes active. Higher priorities run first. Callbacks with equal priority run in registration order. D2RLoader removes the callback when the plugin unloads.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/overlay/callback-registration">const CallbackRegistration*</a> registration<br>Set structSize to CallbackRegistrationSize, flags to zero, and phase to AfterGameUi. The callback must not be null. userData can be null. D2RLoader passes it to the callback unchanged.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/overlay">CallbackHandle*</a> handle<br>Receives the callback handle on success.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader registered the callback and wrote its handle.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The plugin is already active.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The registration has nonzero flags or a phase other than AfterGameUi.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context, registration, handle, or the callback is null, or structSize is too small.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not acquire access to the plugin. The plugin must be loading or active.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not store the registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call, for example when reading or writing a pointer.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/overlay">All functions of OverlayService</a></p>

