---
title: Overlay::TextMetrics
description: >-
  Holds the dimensions that D2RLoader returns from measureText. The plugin sets
  structSize and flags before the call.
published: true
date: '2026-12-06T23:09:09.571Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:09.571Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/overlay.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Set this byte count to TextMetricsSize before the call. D2RLoader writes TextMetricsSize on success.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Text metrics flags. Set this to zero. D2RLoader writes zero on success.</td></tr>
<tr><td><span class="d2rl-name">width</span></td><td><span class="d2rl-type">float</span></td><td>Measured width in pixels. Empty text has zero width.</td></tr>
<tr><td><span class="d2rl-name">height</span></td><td><span class="d2rl-type">float</span></td><td>Measured height in pixels. Empty text has the height of one line at the selected size.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/overlay/measure-text">OverlayService.measureText</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/overlay">All types of D2RLPlugin/overlay.h</a></p>

