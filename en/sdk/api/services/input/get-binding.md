---
title: InputService.getBinding
description: Reads the current binding in one slot of an action that the plugin registered.
published: true
date: '2026-12-06T23:08:04.997Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:04.997Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/input/result">Result</a> getBinding( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/input">ActionHandle</a> action, <a class="d2rl-type" href="/en/sdk/api/types/input/binding-slot">BindingSlot</a> slot, <a class="d2rl-type" href="/en/sdk/api/types/input/binding">Binding*</a> binding )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/input.h</span></div>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/input">ActionHandle</a> action<br>The handle from registerAction.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/input/binding-slot">BindingSlot</a> slot<br>Primary or Secondary.</div></div>
<div><span class="d2rl-n">4</span><div><a class="d2rl-type" href="/en/sdk/api/types/input/binding">Binding*</a> binding<br>A writable binding pointer. An unbound slot has Key::None and Modifier::None.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/input/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>binding has the current binding for the slot.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No registered action has this handle.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The action is built in or belongs to a different plugin instance.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or binding is null, action is InvalidHandle, or slot is invalid.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not grant access to the plugin context, or the action is closing.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>An exception prevented D2RLoader from reading the binding.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a structured exception, for example when it wrote the binding.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/input">All functions of InputService</a></p>

