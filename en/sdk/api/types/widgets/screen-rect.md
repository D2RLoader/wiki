---
title: Widgets::ScreenRect
description: >-
  Holds the scaled bounds of a widget in native UI screen coordinates. D2RLoader
  fills this structure. The coordinates include parent positions, anchors, and
  UI scaling.
published: true
date: '2026-12-06T23:09:20.895Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:20.895Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/widgets.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">x</span></td><td><span class="d2rl-type">float</span></td><td>The horizontal position of the widget's left edge in native UI screen coordinates.</td></tr>
<tr><td><span class="d2rl-name">y</span></td><td><span class="d2rl-type">float</span></td><td>The vertical position of the widget's top edge in native UI screen coordinates.</td></tr>
<tr><td><span class="d2rl-name">width</span></td><td><span class="d2rl-type">float</span></td><td>The width after D2RLoader applies the widget's scale and the effective scale of its parent.</td></tr>
<tr><td><span class="d2rl-name">height</span></td><td><span class="d2rl-type">float</span></td><td>The height after D2RLoader applies the widget's scale and the effective scale of its parent.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/widget/get-widget-screen-rect">WidgetService.getWidgetScreenRect</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/widgets">All types of D2RLPlugin/widgets.h</a></p>

