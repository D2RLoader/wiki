---
title: WidgetService.getDropdownSelection
description: Reads the zero-based state index of a DropdownListWidget.
published: true
date: '2026-12-07T01:00:19.477Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:24.345Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> getDropdownSelection( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <span class="d2rl-type">uint32_t*</span> index )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>UI thread</span><span>After load</span><span>API v0.4.0</span><span>D2RLPlugin/widgets.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasWidgetServiceField(service, WidgetServiceDropdownSelectionFieldEnd)</code> is true.</p>

<p>For the states [&quot;All&quot;, &quot;Unique&quot;], a selection of &quot;Unique&quot; gives 1.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle<br>The DropdownListWidget.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">uint32_t*</span> index<br>Receives the state index.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>index has the state index.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The widget is not a DropdownListWidget.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or index is null, or handle is InvalidHandle.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>The handle was released, or its widget does not exist now.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The handle belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call did not come from the UI thread.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The plugin is not active. It still loads, or it unloads.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The dropdown has no valid states or no valid selection, or D2RLoader could not read its handle table.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call, for example from a pointer that is not valid.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/widget">All functions of WidgetService</a></p>

