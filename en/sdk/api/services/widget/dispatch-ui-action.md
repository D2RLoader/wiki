---
title: WidgetService.dispatchUiAction
description: >-
  Broadcasts a UI message. It has the same target, command, and text shape as a
  native panel message.
published: true
date: '2026-12-06T23:08:23.774Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:23.774Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> dispatchUiAction( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets/ui-action">const UiAction*</a> action )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>UI thread</span><span>After load</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/widgets.h</span></div>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/widgets/ui-action">const UiAction*</a> action<br>The message. Set structSize to UiActionSize.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The message was sent.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The flags of the action are not 0.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or action is null, structSize is too small, target or command is null, empty, or longer than 127 bytes, or text is longer than 4,095 bytes.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call did not come from the UI thread.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The plugin is not active. It still loads, or it unloads.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call, for example from a pointer that is not valid.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/widget">All functions of WidgetService</a></p>

