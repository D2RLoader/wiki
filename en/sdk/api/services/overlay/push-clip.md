---
title: OverlayService.pushClip
description: >-
  Limits later drawing to the area where the requested rectangle and the current
  clip overlap.
published: true
date: '2026-12-06T23:08:17.136Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:17.136Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> pushClip( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/overlay/clip-request">const ClipRequest*</a> request )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Inside its callback</span><span>After load</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/overlay.h</span></div>

<p>Call from inside the frame callback with the canvas of that callback. Match each pushClip with a popClip. D2RLoader restores any clips left at the end of the callback, even when the callback fails.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/overlay/clip-request">const ClipRequest*</a> request<br>Clip rectangle edges in pixels from the top-left corner. Set structSize to ClipRequestSize and flags to zero.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader applied the new clip.</td></tr>
<tr><td><span class="d2rl-type">LimitExceeded</span></td><td>The callback already has 64 clips on its stack.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or request is null, structSize is too small, or canvas is InvalidCanvasHandle. The rectangle edges are not finite or in order.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The request has nonzero flags.</td></tr>
<tr><td><span class="d2rl-type">StaleCanvas</span></td><td>The handle does not identify the current callback's canvas.</td></tr>
<tr><td><span class="d2rl-type">WrongThread</span></td><td>The call came from a different thread than the callback.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The canvas belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not acquire access to the plugin.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not prepare the drawing buffer.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call, for example when reading the request.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/overlay">All functions of OverlayService</a></p>

