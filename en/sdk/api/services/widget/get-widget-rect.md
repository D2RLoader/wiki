---
title: WidgetService.getWidgetRect
description: >-
  Reads the bounds of a widget. The coordinates are local to the parent of the
  widget.
published: true
date: '2026-12-06T23:08:25.044Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:25.044Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> getWidgetRect( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/widgets/rect">Rect*</a> rect )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>UI thread</span><span>After load</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/widgets.h</span></div>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle<br>The widget.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/widgets/rect">Rect*</a> rect<br>Receives the bounds.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>rect has the bounds.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or rect is null, or handle is InvalidHandle.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>The handle was released, or its widget does not exist now.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The handle belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call did not come from the UI thread.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The plugin is not active. It still loads, or it unloads.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not read its handle table.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call, for example from a pointer that is not valid.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/widget">All functions of WidgetService</a></p>

