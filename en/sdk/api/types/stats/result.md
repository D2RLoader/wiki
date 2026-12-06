---
title: Stats::Result
description: Reports the outcome of a StatService call.
published: true
date: '2026-12-06T23:09:18.888Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:18.888Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/stats.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>D2RLoader completed the requested operation.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>A required argument is missing or an input fails validation.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>2</td><td>D2RLoader does not support the option or cannot apply the operation to this unit or value.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>3</td><td>The current thread or callback cannot perform the operation, or D2RLoader encountered an internal error.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>4</td><td>No registered stat rule matches the handle.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>5</td><td>D2RLoader could not obtain access for the plugin.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>6</td><td>The registered rule belongs to a different plugin context or load generation.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>7</td><td>D2RLoader caught a fault during the call, for example while accessing plugin memory.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/stat/read-unit-stat">StatService.readUnitStat</a></li>
<li><a href="/en/sdk/api/services/stat/refresh-unit-stat">StatService.refreshUnitStat</a></li>
<li><a href="/en/sdk/api/services/stat/register-stat-rule">StatService.registerStatRule</a></li>
<li><a href="/en/sdk/api/services/stat/set-unit-stat">StatService.setUnitStat</a></li>
<li><a href="/en/sdk/api/services/stat/unregister-stat-rule">StatService.unregisterStatRule</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/stats">All types of D2RLPlugin/stats.h</a></p>

