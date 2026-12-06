---
title: WidgetService.findWidget
description: >-
  Finds a widget by its name. The search covers the widgets below the parent
  handle.
published: true
date: '2026-12-06T23:08:24.055Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:24.055Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> findWidget( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> parent, <span class="d2rl-type">const char*</span> name, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>UI thread</span><span>After load</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/widgets.h</span></div>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> parent<br>The handle of a panel or a widget to search below.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">const char*</span> name<br>The widget name.</div></div>
<div><span class="d2rl-n">4</span><div><a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle*</a> handle<br>Receives the handle of the widget.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>handle has the handle of the widget.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The parent does not exist now, or no widget below it has this name.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The parent is 32 levels below its panel. A handle cannot go deeper.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context, name, or handle is null, parent is InvalidHandle, or name is empty or longer than 127 bytes.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>The parent handle was released.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The parent handle belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call did not come from the UI thread.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The plugin is not active. It still loads, or it unloads.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The plugin has the maximum number of handles, or D2RLoader could not save the handle.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call, for example from a pointer that is not valid.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/widget">All functions of WidgetService</a></p>

