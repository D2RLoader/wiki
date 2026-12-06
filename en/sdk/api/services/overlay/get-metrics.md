---
title: OverlayService.getMetrics
description: >-
  Reads the metrics of the latest overlay frame. A plugin does not need to
  register a callback to read them.
published: true
date: '2026-12-06T23:08:16.715Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:16.715Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> getMetrics( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/overlay/metrics">Metrics*</a> metrics )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/overlay.h</span></div>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/overlay/metrics">Metrics*</a> metrics<br>Receives the frame number, screen dimensions and default text size in pixels, and time between frames in seconds. Set structSize to MetricsSize and flags to zero before the call.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/overlay/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>metrics has the latest overlay metrics.</td></tr>
<tr><td><span class="d2rl-type">NotReady</span></td><td>D2RLoader has not recorded overlay metrics yet.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>metrics has nonzero flags.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or metrics is null, or structSize is too small.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not acquire access to the plugin. The plugin must be loading or active.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader encountered an exception while reading the metrics.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call, for example when reading or writing metrics.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/overlay">All functions of OverlayService</a></p>

