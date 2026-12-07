---
title: WidgetService.setSliderValue
description: Sets the value of a slider widget. The call does not send a UI message.
published: true
date: '2026-12-07T01:37:32.409Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:26.146Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> setSliderValue( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <span class="d2rl-type">int32_t</span> value )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>UI thread</span><span>After load</span><span>API v0.4.0</span><span>D2RLPlugin/widgets.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasWidgetServiceField(service, WidgetServiceSetSliderValueFieldEnd)</code> is true.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle<br>The slider widget.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">int32_t</span> value<br>The new value. It must be in the range from the minimum to the maximum of the slider.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The slider has the new value.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The widget is not a SettingsSliderWidget.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null, handle is InvalidHandle, or value is outside the range of the slider.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>The handle was released, or its widget does not exist now.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The handle belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call did not come from the UI thread.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The plugin is not active. It still loads, or it unloads.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The minimum of the slider is above its maximum, or D2RLoader could not read its handle table.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call, for example from a pointer that is not valid.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/widget">All functions of WidgetService</a></p>

