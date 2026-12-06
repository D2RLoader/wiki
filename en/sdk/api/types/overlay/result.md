---
title: Overlay::Result
description: Reports the result of an overlay service call.
published: true
date: '2026-12-06T23:09:09.396Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:09.396Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/overlay.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>The operation completed successfully.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>A required argument is missing, a value is invalid, or popClip has no clip to remove.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>2</td><td>The call requested unsupported flags or an unsupported callback phase.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>3</td><td>D2RLoader could not obtain access for the plugin in its current state.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>4</td><td>The plugin tried to register a frame callback when it was not loading.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>5</td><td>The callback handle does not identify a current registration.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>6</td><td>The callback registration or canvas belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">NotReady</span></td><td>7</td><td>D2RLoader has not sampled overlay metrics yet.</td></tr>
<tr><td><span class="d2rl-type">WrongThread</span></td><td>8</td><td>The call came from a different thread than the frame callback that owns the canvas.</td></tr>
<tr><td><span class="d2rl-type">StaleCanvas</span></td><td>9</td><td>The handle does not match a canvas in a running frame callback.</td></tr>
<tr><td><span class="d2rl-type">LimitExceeded</span></td><td>10</td><td>The text is longer than MaxTextBytes or the canvas already has 64 pushed clips.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>11</td><td>D2RLoader caught a fault during the service call, for example while reading input or writing output.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>12</td><td>D2RLoader could not complete the operation, for example because the drawing buffer or font was not ready.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/overlay/draw-filled-rectangle">OverlayService.drawFilledRectangle</a></li>
<li><a href="/en/sdk/api/services/overlay/draw-line">OverlayService.drawLine</a></li>
<li><a href="/en/sdk/api/services/overlay/draw-rectangle">OverlayService.drawRectangle</a></li>
<li><a href="/en/sdk/api/services/overlay/draw-text">OverlayService.drawText</a></li>
<li><a href="/en/sdk/api/services/overlay/get-metrics">OverlayService.getMetrics</a></li>
<li><a href="/en/sdk/api/services/overlay/measure-text">OverlayService.measureText</a></li>
<li><a href="/en/sdk/api/services/overlay/pop-clip">OverlayService.popClip</a></li>
<li><a href="/en/sdk/api/services/overlay/push-clip">OverlayService.pushClip</a></li>
<li><a href="/en/sdk/api/services/overlay/register-frame-callback">OverlayService.registerFrameCallback</a></li>
<li><a href="/en/sdk/api/services/overlay/unregister-frame-callback">OverlayService.unregisterFrameCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/overlay">All types of D2RLPlugin/overlay.h</a></p>

