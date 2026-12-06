---
title: Panels::PresentationState
description: >-
  Describes whether a panel is open. D2RLoader derives this state from the
  native widget and reports it in PanelInfo.
published: true
date: '2026-12-06T23:09:11.321Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:11.321Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/panels.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Unknown</span></td><td>0</td><td>The native widget is visible but inactive, or active but hidden.</td></tr>
<tr><td><span class="d2rl-type">Closed</span></td><td>1</td><td>The panel is staged, has no cached widget, or has a widget that is both hidden and inactive.</td></tr>
<tr><td><span class="d2rl-type">Open</span></td><td>2</td><td>The native widget is both visible and active.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/panels/panel-info">Panels::PanelInfo</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/panels">All types of D2RLPlugin/panels.h</a></p>

