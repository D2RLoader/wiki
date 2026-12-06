---
title: Widgets::UiAction
description: >-
  Describes a native UI message to broadcast. The plugin fills this structure
  and D2RLoader copies its strings during the call.
published: true
date: '2026-12-06T23:09:21.165Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:21.165Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/widgets.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to UiActionSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Message options. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">target</span></td><td><span class="d2rl-type">const char*</span></td><td>The message target. Supply a null-terminated name of 1 to 127 bytes.</td></tr>
<tr><td><span class="d2rl-name">command</span></td><td><span class="d2rl-type">const char*</span></td><td>The command for the target. Supply a null-terminated name of 1 to 127 bytes.</td></tr>
<tr><td><span class="d2rl-name">text</span></td><td><span class="d2rl-type">const char*</span></td><td>The optional text argument. Use null for no argument, or a null-terminated string of 0 to 4,095 bytes.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/widget/dispatch-ui-action">WidgetService.dispatchUiAction</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/widgets">All types of D2RLPlugin/widgets.h</a></p>

