---
title: Widgets::State
description: >-
  Holds the widget's own visibility, enabled state, and focus state. D2RLoader
  fills it in getWidgetState.
published: true
date: '2026-12-06T23:09:21.032Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:21.032Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/widgets.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">visible</span></td><td><span class="d2rl-type">bool</span></td><td>True if the native widget's visible flag is set. This does not check whether a parent is hidden.</td></tr>
<tr><td><span class="d2rl-name">enabled</span></td><td><span class="d2rl-type">bool</span></td><td>True if the native widget's active flag is set. This does not check whether a parent is inactive.</td></tr>
<tr><td><span class="d2rl-name">focused</span></td><td><span class="d2rl-type">bool</span></td><td>True if the widget itself is the active focus target of the root UI focus manager.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/widget/get-widget-state">WidgetService.getWidgetState</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/widgets">All types of D2RLPlugin/widgets.h</a></p>

