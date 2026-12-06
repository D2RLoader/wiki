---
title: OverlayService.drawText
description: Draws UTF-8 text on the overlay.
published: true
date: '2026-12-06T23:08:16.581Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:16.581Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> drawText( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/overlay/text-request">const TextRequest*</a> request )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Inside its callback</span><span>After load</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/overlay.h</span></div>

<p>Call from inside the frame callback with the canvas of that callback. Use a text size greater than zero and at most 512 pixels, or zero for the default size of the frame.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/overlay/text-request">const TextRequest*</a> request<br>Text and its position in pixels from the top-left corner. Each color channel must be from 0.0 to 1.0. Set structSize to TextRequestSize. Set flags, reserved, and reserved2 to zero. textLength counts up to 4,096 bytes. The text needs no trailing null byte. text can be null if textLength is zero.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader accepted the text. Empty text draws nothing.</td></tr>
<tr><td><span class="d2rl-type">LimitExceeded</span></td><td>textLength is greater than 4,096 bytes.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or request is null, structSize is too small, or canvas is InvalidCanvasHandle. The position is not finite, the text size or a color channel is invalid, a reserved field is nonzero, or text is null with a nonzero textLength.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The request has nonzero flags.</td></tr>
<tr><td><span class="d2rl-type">StaleCanvas</span></td><td>The handle does not identify the current callback's canvas.</td></tr>
<tr><td><span class="d2rl-type">WrongThread</span></td><td>The call came from a different thread than the callback.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The canvas belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not acquire access to the plugin.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The drawing buffer is not ready, D2RLoader could not add the text, or D2RLoader caught a C++ exception.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call, for example when reading the request or text.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/overlay">All functions of OverlayService</a></p>

