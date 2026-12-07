---
title: Types of overlay.h
description: >-
  The types of D2RLPlugin/overlay.h: 13 structs, 2 enums, 1 callback type, 2
  handles.
published: true
date: '2026-12-07T01:02:30.746Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:07.343Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/overlay/callback-registration">Overlay::CallbackRegistration</a></td><td>Describes a frame callback. The plugin fills this structure and registers it during plugin load.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/overlay/clip-request">Overlay::ClipRequest</a></td><td>Describes the clip rectangle that the plugin passes to pushClip.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/overlay/color">Overlay::Color</a></td><td>Describes an overlay color. Each channel must be finite and between 0.0 and 1.0, inclusive.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/overlay/filled-rectangle-request">Overlay::FilledRectangleRequest</a></td><td>Describes the filled rectangle that the plugin passes to drawFilledRectangle.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/overlay/frame">Overlay::Frame</a></td><td>Holds the canvas and metrics that D2RLoader supplies to a frame callback. Overlay coordinates use the top-left corner of the client area as (0, 0). The frame pointer is valid only during the callback.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/overlay/line-request">Overlay::LineRequest</a></td><td>Describes the line segment that the plugin passes to drawLine.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/overlay/measure-text-request">Overlay::MeasureTextRequest</a></td><td>Describes the text that the plugin passes to measureText.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/overlay/metrics">Overlay::Metrics</a></td><td>Holds the latest overlay metrics. The plugin sets structSize and flags before calling getMetrics. D2RLoader samples metrics even if the plugin has no frame callback.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/overlay/point">Overlay::Point</a></td><td>Describes a position in the overlay. Its origin is the top-left corner of the game window's client area. Both coordinates must be finite.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/overlay/rect">Overlay::Rect</a></td><td>Describes an axis-aligned rectangle in overlay coordinates. All four edges must be finite. The left edge cannot exceed the right edge, and the top edge cannot exceed the bottom edge.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/overlay/rectangle-request">Overlay::RectangleRequest</a></td><td>Describes the rectangle outline that the plugin passes to drawRectangle.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/overlay/text-metrics">Overlay::TextMetrics</a></td><td>Holds the dimensions that D2RLoader returns from measureText. The plugin sets structSize and flags before the call.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/overlay/text-request">Overlay::TextRequest</a></td><td>Describes the text that the plugin passes to drawText.</td><td>0.3.0</td></tr>
</tbody></table>

<h2>Enums</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/overlay/phase">Overlay::Phase</a></td><td>Selects when D2RLoader runs a frame callback.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/overlay/result">Overlay::Result</a></td><td>Reports the result of an overlay service call.</td><td>0.3.0</td></tr>
</tbody></table>

<h2>Callback types</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/overlay/frame-callback">Overlay::FrameCallback</a></td><td>Lets a plugin draw an overlay during the local client's render pass.</td><td>0.3.0</td></tr>
</tbody></table>

<h2>Handles</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Overlay::CallbackHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a frame callback registration. D2RLoader returns this handle for use with unregisterFrameCallback. InvalidCallbackHandle does not identify a registration.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-type">Overlay::CanvasHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies the canvas that D2RLoader supplies to one frame callback invocation. Use it only during that invocation and only on its thread. InvalidCanvasHandle does not identify a canvas.</td><td>0.3.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

