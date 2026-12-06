---
title: OverlayService.measureText
description: Measures UTF-8 text in pixels without drawing it.
published: true
date: '2026-12-06T23:08:16.856Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:16.856Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> measureText( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/overlay/measure-text-request">const MeasureTextRequest*</a> request, <a class="d2rl-type" href="/en/sdk/api/types/overlay/text-metrics">TextMetrics*</a> metrics )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Inside its callback</span><span>After load</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/overlay.h</span></div>

<p>Call from inside the frame callback with the canvas of that callback. Use a text size greater than zero and at most 512 pixels, or zero for the default size of the frame.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/overlay/measure-text-request">const MeasureTextRequest*</a> request<br>Text and its size. Set structSize to MeasureTextRequestSize. Set flags, reserved, and reserved2 to zero. textLength counts up to 4,096 bytes. The text needs no trailing null byte. text can be null if textLength is zero.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/overlay/text-metrics">TextMetrics*</a> metrics<br>Receives the width and height in pixels. Set structSize to TextMetricsSize and flags to zero.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>metrics has the width and height. Empty text has zero width and the height of one line.</td></tr>
<tr><td><span class="d2rl-type">LimitExceeded</span></td><td>textLength is greater than 4,096 bytes.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context, request, or metrics is null, or either structSize is too small. The canvas is InvalidCanvasHandle, the text size is out of range or not finite, a reserved field is nonzero, or text is null with a nonzero textLength.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>request or metrics has nonzero flags.</td></tr>
<tr><td><span class="d2rl-type">StaleCanvas</span></td><td>The handle does not identify the current callback's canvas.</td></tr>
<tr><td><span class="d2rl-type">WrongThread</span></td><td>The call came from a different thread than the callback.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The canvas belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not acquire access to the plugin.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The overlay font is unavailable, or D2RLoader caught a C++ exception.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call, for example when reading text or writing metrics.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/overlay">All functions of OverlayService</a></p>

