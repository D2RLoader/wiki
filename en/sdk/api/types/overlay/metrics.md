---
title: Overlay::Metrics
description: >-
  Holds the latest overlay metrics. The plugin sets structSize and flags before
  calling getMetrics. D2RLoader samples metrics even if the plugin has no frame
  callback.
published: true
date: '2026-12-06T23:09:08.692Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:08.692Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/overlay.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Set this byte count to MetricsSize before the call. D2RLoader writes MetricsSize on success.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Metrics flags. Set this to zero. D2RLoader writes zero on success.</td></tr>
<tr><td><span class="d2rl-name">frameNumber</span></td><td><span class="d2rl-type">uint64_t</span></td><td>Number of the most recent overlay frame. It starts at 1 and skips zero when the counter wraps.</td></tr>
<tr><td><span class="d2rl-name">screenWidth</span></td><td><span class="d2rl-type">float</span></td><td>Latest sampled width of the game window's client area in pixels.</td></tr>
<tr><td><span class="d2rl-name">screenHeight</span></td><td><span class="d2rl-type">float</span></td><td>Latest sampled height of the game window's client area in pixels.</td></tr>
<tr><td><span class="d2rl-name">deltaTimeSeconds</span></td><td><span class="d2rl-type">float</span></td><td>Seconds that elapsed between the last two overlay timing samples.</td></tr>
<tr><td><span class="d2rl-name">defaultTextSize</span></td><td><span class="d2rl-type">float</span></td><td>Default text size in pixels for the sampled frame, with a minimum of one pixel.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/overlay/get-metrics">OverlayService.getMetrics</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/overlay">All types of D2RLPlugin/overlay.h</a></p>

