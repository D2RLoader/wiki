---
title: WidgetService.focusWidget
description: Gives the keyboard focus to a widget.
published: true
date: '2026-12-07T01:37:30.745Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:24.193Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> focusWidget( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>UI thread</span><span>After load</span><span>API v0.4.0</span><span>D2RLPlugin/widgets.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasWidgetServiceField(service, WidgetServiceFocusWidgetFieldEnd)</code> is true.</p>

<p>The call needs an open, active panel and a visible, active focusable widget in that panel.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle<br>The focusable widget.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The widget has the keyboard focus.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The widget is not a FocusableWidget.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null, or handle is InvalidHandle.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>The handle was released, its widget does not exist now, or the widget is not below its panel any more.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The handle belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call did not come from the UI thread, the panel is not visible and active, or the widget or one of its parents is hidden or inactive.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The plugin is not active. It still loads, or it unloads.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2R has no focus manager now, or D2RLoader could not read its handle table.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call, for example from a pointer that is not valid.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/widget">All functions of WidgetService</a></p>

