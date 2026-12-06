---
title: OverlayService.popClip
description: Removes the most recent clip and restores the previous clip.
published: true
date: '2026-12-06T23:08:16.998Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:16.998Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> popClip( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/overlay">CanvasHandle</a> canvas )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Inside its callback</span><span>After load</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/overlay.h</span></div>

<p>Call from inside the frame callback with the canvas of that callback. Use popClip after a successful pushClip.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/overlay">CanvasHandle</a> canvas<br>The canvas handle from the current frame callback.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader removed the top clip and restored the preceding clip.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null, canvas is InvalidCanvasHandle, or the clip stack is empty.</td></tr>
<tr><td><span class="d2rl-type">StaleCanvas</span></td><td>The handle does not identify the current callback's canvas.</td></tr>
<tr><td><span class="d2rl-type">WrongThread</span></td><td>The call came from a different thread than the callback.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The canvas belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not acquire access to the plugin.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not prepare the drawing buffer.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a structured exception during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/overlay">All functions of OverlayService</a></p>

