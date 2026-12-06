---
title: Panels::ControllerRouteFlags
description: >-
  Selects how a controller route presents its panel. The plugin sets these bits
  in ControllerRouteRegistration.
published: true
date: '2026-12-06T23:09:10.328Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:10.328Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/panels.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">None</span></td><td>0</td><td>Opens and focuses only the plugin panel. The panel cannot use GameplayLeftSlot.</td></tr>
<tr><td><span class="d2rl-type">PairWithPlayerInventory</span></td><td>1</td><td>Uses the two-panel controller display. Set GameplayLeftSlot on the registered panel to put it on the left and open stock player inventory as its separate companion on the right. D2RLoader closes that companion when the route closes, as it does for the stock hireling inventory tab.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/panels/controller-route-registration">Panels::ControllerRouteRegistration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/panels">All types of D2RLPlugin/panels.h</a></p>

