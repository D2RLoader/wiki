---
title: Overlay::TextRequest
description: Describes the text that the plugin passes to drawText.
published: true
date: '2026-12-06T23:09:09.707Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:09.707Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/overlay.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The request size in bytes. Set this to TextRequestSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Text drawing flags. Set this to zero in version 1.</td></tr>
<tr><td><span class="d2rl-name">canvas</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/overlay">CanvasHandle</a></td><td>The canvas from the frame callback that draws the text.</td></tr>
<tr><td><span class="d2rl-name">position</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/overlay/point">Point</a></td><td>Starting position of the text in overlay coordinates.</td></tr>
<tr><td><span class="d2rl-name">color</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/overlay/color">Color</a></td><td>Color and opacity of the text.</td></tr>
<tr><td><span class="d2rl-name">textSize</span></td><td><span class="d2rl-type">float</span></td><td>Text size in pixels. Use a finite value from 0 to 512. Zero selects Frame::defaultTextSize.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. Set this to zero.</td></tr>
<tr><td><span class="d2rl-name">text</span></td><td><span class="d2rl-type">const char*</span></td><td>UTF-8 bytes to draw. A trailing null is not required. This pointer can be null when textLength is zero.</td></tr>
<tr><td><span class="d2rl-name">textLength</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Number of text bytes to read. The maximum is MaxTextBytes (4,096 bytes).</td></tr>
<tr><td><span class="d2rl-name">reserved2</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. Set this to zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/overlay/draw-text">OverlayService.drawText</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/overlay">All types of D2RLPlugin/overlay.h</a></p>

