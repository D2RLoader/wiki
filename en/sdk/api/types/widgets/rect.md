---
title: Widgets::Rect
description: >-
  Holds a rectangle in coordinates local to the widget's parent. The plugin
  supplies a rectangle to set bounds or fit a sprite. D2RLoader fills it when
  the plugin reads local widget bounds.
published: true
date: '2026-12-06T23:09:20.495Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:20.495Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/widgets.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">x</span></td><td><span class="d2rl-type">int32_t</span></td><td>The horizontal position in the parent's local coordinates, before UI scaling.</td></tr>
<tr><td><span class="d2rl-name">y</span></td><td><span class="d2rl-type">int32_t</span></td><td>The vertical position in the parent's local coordinates, before UI scaling.</td></tr>
<tr><td><span class="d2rl-name">width</span></td><td><span class="d2rl-type">int32_t</span></td><td>The width before UI scaling. Use zero or greater for setWidgetRect, or 1 to 4,096 for setImageSprite.</td></tr>
<tr><td><span class="d2rl-name">height</span></td><td><span class="d2rl-type">int32_t</span></td><td>The height before UI scaling. Use zero or greater for setWidgetRect, or 1 to 4,096 for setImageSprite.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/widget/get-widget-rect">WidgetService.getWidgetRect</a></li>
<li><a href="/en/sdk/api/services/widget/set-image-sprite">WidgetService.setImageSprite</a></li>
<li><a href="/en/sdk/api/services/widget/set-widget-rect">WidgetService.setWidgetRect</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/widgets">All types of D2RLPlugin/widgets.h</a></p>

