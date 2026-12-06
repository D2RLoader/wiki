---
title: Overlay::ClipRequest
description: Describes the clip rectangle that the plugin passes to pushClip.
published: true
date: '2026-12-06T23:09:07.659Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:07.659Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/overlay.h</span></div>

<p>A clip limits later drawing in the same callback. Match each push with a pop to restore the previous clip. D2RLoader restores any clips still on the stack when the callback ends.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The request size in bytes. Set this to ClipRequestSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Clip flags. Set this to zero in version 1.</td></tr>
<tr><td><span class="d2rl-name">canvas</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/overlay">CanvasHandle</a></td><td>The canvas from the frame callback that sets the clip.</td></tr>
<tr><td><span class="d2rl-name">rect</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/overlay/rect">Rect</a></td><td>Bounds to intersect with the current clip, in overlay coordinates.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/overlay/push-clip">OverlayService.pushClip</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/overlay">All types of D2RLPlugin/overlay.h</a></p>

