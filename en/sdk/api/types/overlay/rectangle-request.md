---
title: Overlay::RectangleRequest
description: Describes the rectangle outline that the plugin passes to drawRectangle.
published: true
date: '2026-12-06T23:09:09.251Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:09.251Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/overlay.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The request size in bytes. Set this to RectangleRequestSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Rectangle outline flags. Set this to zero in version 1.</td></tr>
<tr><td><span class="d2rl-name">canvas</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/overlay">CanvasHandle</a></td><td>The canvas from the frame callback that draws the outline.</td></tr>
<tr><td><span class="d2rl-name">rect</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/overlay/rect">Rect</a></td><td>Edges of the outlined rectangle in overlay coordinates.</td></tr>
<tr><td><span class="d2rl-name">color</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/overlay/color">Color</a></td><td>Color and opacity of the outline.</td></tr>
<tr><td><span class="d2rl-name">rounding</span></td><td><span class="d2rl-type">float</span></td><td>Requested corner radius in pixels. It must be finite and nonnegative. The outline has sharp corners even when this value is positive.</td></tr>
<tr><td><span class="d2rl-name">thickness</span></td><td><span class="d2rl-type">float</span></td><td>Outline width in pixels. It must be finite and positive. Values up to one use a one-pixel outline.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/overlay/draw-rectangle">OverlayService.drawRectangle</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/overlay">All types of D2RLPlugin/overlay.h</a></p>

