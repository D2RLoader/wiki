---
title: OverlayService
description: The 10 functions of OverlayService, declared in D2RLPlugin/overlay.h.
published: true
date: '2026-12-07T00:59:55.414Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:15.985Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/overlay">Types of overlay.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> OverlayService.<a href="/en/sdk/api/services/overlay/draw-filled-rectangle">drawFilledRectangle</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/overlay/filled-rectangle-request">const FilledRectangleRequest*</a> request ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Draws a filled rectangle with sharp corners.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> OverlayService.<a href="/en/sdk/api/services/overlay/draw-line">drawLine</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/overlay/line-request">const LineRequest*</a> request ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Draws a line between two points on the overlay. Use the canvas of the current frame callback.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> OverlayService.<a href="/en/sdk/api/services/overlay/draw-rectangle">drawRectangle</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/overlay/rectangle-request">const RectangleRequest*</a> request ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Draws a rectangle outline with sharp corners.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> OverlayService.<a href="/en/sdk/api/services/overlay/draw-text">drawText</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/overlay/text-request">const TextRequest*</a> request ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Draws UTF-8 text on the overlay.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> OverlayService.<a href="/en/sdk/api/services/overlay/get-metrics">getMetrics</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/overlay/metrics">Metrics*</a> metrics ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Reads the metrics of the latest overlay frame. A plugin does not need to register a callback to read them.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> OverlayService.<a href="/en/sdk/api/services/overlay/measure-text">measureText</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/overlay/measure-text-request">const MeasureTextRequest*</a> request, <a class="d2rl-type" href="/en/sdk/api/types/overlay/text-metrics">TextMetrics*</a> metrics ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Measures UTF-8 text in pixels without drawing it.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> OverlayService.<a href="/en/sdk/api/services/overlay/pop-clip">popClip</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/overlay">CanvasHandle</a> canvas ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Removes the most recent clip and restores the previous clip.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> OverlayService.<a href="/en/sdk/api/services/overlay/push-clip">pushClip</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/overlay/clip-request">const ClipRequest*</a> request ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Limits later drawing to the area where the requested rectangle and the current clip overlap.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> OverlayService.<a href="/en/sdk/api/services/overlay/register-frame-callback">registerFrameCallback</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/overlay/callback-registration">const CallbackRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/overlay">CallbackHandle*</a> handle ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Registers a frame callback that draws after the normal game UI.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> OverlayService.<a href="/en/sdk/api/services/overlay/unregister-frame-callback">unregisterFrameCallback</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/overlay">CallbackHandle</a> handle ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Removes a frame callback. This call waits for a running callback to finish unless the callback removes itself.</p>
</div>

