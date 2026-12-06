---
title: InputService.registerAction
description: Registers a named keyboard action for the local game's Controls menu.
published: true
date: '2026-12-06T23:08:05.145Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:05.145Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/input/result">Result</a> registerAction( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/input/action-registration">const ActionRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/input">ActionHandle*</a> action )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Any thread</span><span>Load only</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/input.h</span></div>

<p>The action becomes active when the plugin finishes loading. Its callback runs in the normal in-game keyboard context. A focused input box in a TextEntry plugin panel suppresses action presses.</p>

<p>D2RLoader copies the text and callback fields. It uses saved bindings in place of the supplied defaults. Keep logicalId stable and unique within the plugin so the player keeps those bindings.</p>

<p>Use a nonempty, null-terminated logicalId. It accepts lowercase ASCII letters, digits, hyphens, underscores, and periods. Use null-terminated UTF-8 for displayName and category. Each can have at most 2,147,483,647 bytes before the null. displayName must not be empty. An empty category uses Extensions. A null category is invalid.</p>

<p>Each default binding uses a supported key and at most one modifier. Shift, Control, and Alt cannot be the key. Use Key::None with Modifier::None for an unbound slot.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context with a nonempty plugin ID. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/input/action-registration">const ActionRegistration*</a> registration<br>A nonnull action description. Set structSize to ActionRegistrationSize and supply a callback. userData may be null.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/input">ActionHandle*</a> action<br>A writable handle pointer. D2RLoader writes InvalidHandle before it validates the registration.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/input/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>action has the new handle.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>An action with this logicalId is already registered for this plugin ID and is not closing.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>flags is not zero.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>A required pointer is null, the plugin ID is empty, structSize is less than ActionRegistrationRequiredSize, or the registration text or a default binding is invalid.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The plugin is active. Register an action while the plugin loads.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not grant access to the plugin context for registration.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>An exception prevented D2RLoader from preparing or storing the action.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a structured exception, for example when it read or wrote plugin memory.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/input">All functions of InputService</a></p>

