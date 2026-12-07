---
title: WidgetService.setWidgetEventMessage
description: >-
  Sends a button click, an input change, an input Enter, or a dropdown change to
  a target and a command.
published: true
date: '2026-12-07T01:00:26.941Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:26.833Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> setWidgetEventMessage( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/widgets/event-kind">EventKind</a> event, <span class="d2rl-type">const char*</span> target, <span class="d2rl-type">const char*</span> command )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>UI thread</span><span>After load</span><span>API v0.4.0</span><span>D2RLPlugin/widgets.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasWidgetServiceField(service, WidgetServiceSetWidgetEventMessageFieldEnd)</code> is true.</p>

<p>Call it after each open of the panel. For these events, omit the matching message field from the layout and read the UiMessageEvent that results.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle<br>The widget.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/widgets/event-kind">EventKind</a> event<br>The event to send.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">const char*</span> target<br>The message target. A nonempty name of at most 127 bytes.</div></div>
<div><span class="d2rl-n">5</span><div><span class="d2rl-type">const char*</span> command<br>The message command. A nonempty name of at most 127 bytes.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The widget sends the event to this target and command.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The widget does not have this event. Click needs a ButtonWidget, InputChanged and InputReturn need an InputTextBoxWidget, and DropdownChanged needs a DropdownListWidget.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context, target, or command is null, handle is InvalidHandle, target or command is empty or longer than 127 bytes, or event is not a value of EventKind.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>The handle was released, or its widget does not exist now.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The handle belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call did not come from the UI thread.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The plugin is not active. It still loads, or it unloads.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not read its handle table.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call, for example from a pointer that is not valid.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/widget">All functions of WidgetService</a></p>

