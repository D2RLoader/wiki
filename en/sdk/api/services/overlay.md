---
title: OverlayService
description: The 10 functions of OverlayService, declared in D2RLPlugin/overlay.h.
published: true
date: '2026-12-06T23:08:15.985Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:15.985Z'
---

<table class="d2rl-functions"><thead><tr><th>Function</th><th>What it does</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/overlay/draw-filled-rectangle">drawFilledRectangle</a></td><td>Draws a filled rectangle with sharp corners.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/overlay/draw-line">drawLine</a></td><td>Draws a line between two points on the overlay.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/overlay/draw-rectangle">drawRectangle</a></td><td>Draws a rectangle outline with sharp corners.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/overlay/draw-text">drawText</a></td><td>Draws UTF-8 text on the overlay.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/overlay/get-metrics">getMetrics</a></td><td>Reads the metrics of the latest overlay frame. A plugin does not need to register a callback to read them.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/overlay/measure-text">measureText</a></td><td>Measures UTF-8 text in pixels without drawing it.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/overlay/pop-clip">popClip</a></td><td>Removes the most recent clip and restores the previous clip.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/overlay/push-clip">pushClip</a></td><td>Limits later drawing to the area where the requested rectangle and the current clip overlap.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/overlay/register-frame-callback">registerFrameCallback</a></td><td>Registers a frame callback that draws after the normal game UI.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/overlay/unregister-frame-callback">unregisterFrameCallback</a></td><td>Removes a frame callback. This call waits for a running callback to finish unless the callback removes itself.</td><td>0.3.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/overlay">The types of D2RLPlugin/overlay.h</a></p>

