---
title: Overlay::Frame
description: >-
  Holds the canvas and metrics that D2RLoader supplies to a frame callback.
  Overlay coordinates use the top-left corner of the client area as (0, 0). The
  frame pointer is valid only during the callback.
published: true
date: '2026-12-06T23:09:08.107Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:08.107Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/overlay.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. D2RLoader sets this to FrameSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Frame flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">canvas</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/overlay">CanvasHandle</a></td><td>The handle for drawing, measuring text, or clipping during this callback on its thread.</td></tr>
<tr><td><span class="d2rl-name">frameNumber</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The overlay frame number. All callbacks in the same overlay frame receive the same number.</td></tr>
<tr><td><span class="d2rl-name">screenWidth</span></td><td><span class="d2rl-type">float</span></td><td>Width of the game window's client area in pixels.</td></tr>
<tr><td><span class="d2rl-name">screenHeight</span></td><td><span class="d2rl-type">float</span></td><td>Height of the game window's client area in pixels.</td></tr>
<tr><td><span class="d2rl-name">deltaTimeSeconds</span></td><td><span class="d2rl-type">float</span></td><td>Seconds since the previous overlay timing sample.</td></tr>
<tr><td><span class="d2rl-name">defaultTextSize</span></td><td><span class="d2rl-type">float</span></td><td>Text size in pixels used when a draw or measure request sets textSize to zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/overlay/frame-callback">Overlay::FrameCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/overlay">All types of D2RLPlugin/overlay.h</a></p>

