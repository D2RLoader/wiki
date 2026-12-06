---
title: Overlay::Rect
description: >-
  Describes an axis-aligned rectangle in overlay coordinates. All four edges
  must be finite. The left edge cannot exceed the right edge, and the top edge
  cannot exceed the bottom edge.
published: true
date: '2026-12-06T23:09:09.105Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:09.105Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/overlay.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">left</span></td><td><span class="d2rl-type">float</span></td><td>Position of the left edge in pixels from the overlay origin.</td></tr>
<tr><td><span class="d2rl-name">top</span></td><td><span class="d2rl-type">float</span></td><td>Position of the top edge in pixels from the overlay origin.</td></tr>
<tr><td><span class="d2rl-name">right</span></td><td><span class="d2rl-type">float</span></td><td>Position of the right edge in pixels from the overlay origin.</td></tr>
<tr><td><span class="d2rl-name">bottom</span></td><td><span class="d2rl-type">float</span></td><td>Position of the bottom edge in pixels from the overlay origin.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/overlay/clip-request">Overlay::ClipRequest</a></li>
<li><a href="/en/sdk/api/types/overlay/filled-rectangle-request">Overlay::FilledRectangleRequest</a></li>
<li><a href="/en/sdk/api/types/overlay/rectangle-request">Overlay::RectangleRequest</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/overlay">All types of D2RLPlugin/overlay.h</a></p>

