---
title: Types of widgets.h
description: 'The types of D2RLPlugin/widgets.h: 4 structs, 2 enums, 1 handle.'
published: true
date: '2026-12-06T23:09:20.087Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:20.087Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/widgets/rect">Widgets::Rect</a></td><td>Holds a rectangle in coordinates local to the widget's parent. The plugin supplies a rectangle to set bounds or fit a sprite. D2RLoader fills it when the plugin reads local widget bounds.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/widgets/screen-rect">Widgets::ScreenRect</a></td><td>Holds the scaled bounds of a widget in native UI screen coordinates. D2RLoader fills this structure. The coordinates include parent positions, anchors, and UI scaling.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/widgets/state">Widgets::State</a></td><td>Holds the widget's own visibility, enabled state, and focus state. D2RLoader fills it in getWidgetState.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/widgets/ui-action">Widgets::UiAction</a></td><td>Describes a native UI message to broadcast. The plugin fills this structure and D2RLoader copies its strings during the call.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Enums</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/widgets/event-kind">Widgets::EventKind</a></td><td>Selects which native widget event message the plugin configures with setWidgetEventMessage.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/widgets/result">Widgets::Result</a></td><td>Reports the outcome of a WidgetService call. D2RLoader returns one of these values.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Handles</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Widgets::WidgetHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a widget path owned by the calling plugin. D2RLoader assigns the handle and resolves the path when a call needs the widget. The handle survives closing and reopening the panel. InvalidHandle (zero) identifies no widget path. Each distinct path uses one handle. A second lookup of the same path returns the same handle until the plugin releases it. For example, a panel, a row in it, and a label in that row use three handles. A plugin can hold up to 16,384 handles at once (256 before D2RLoader 1.4.0). At the limit, findPanel and findWidget return Unavailable for a new path. Call releaseHandle when the plugin no longer needs a handle. D2RLoader releases all of its handles when the plugin unloads.</td><td>0.2.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

