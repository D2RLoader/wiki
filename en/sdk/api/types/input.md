---
title: Types of input.h
description: >-
  The types of D2RLPlugin/input.h: 5 structs, 8 enums, 2 callback types, 2
  handles.
published: true
date: '2026-12-07T01:37:47.612Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:44.316Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/input/action-event">Input::ActionEvent</a></td><td>Holds an action press or release. D2RLoader fills it for the action callback.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/input/action-registration">Input::ActionRegistration</a></td><td>Describes a keyboard action that the plugin registers while it loads.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/input/binding">Input::Binding</a></td><td>Holds a keyboard shortcut. The plugin supplies defaults, and D2RLoader reports the current bindings.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/input/key-event">Input::KeyEvent</a></td><td>Holds a local keyboard event. D2RLoader fills it for the listener callback.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/input/key-listener-registration">Input::KeyListenerRegistration</a></td><td>Describes a key listener that the plugin registers while it loads.</td><td>0.4.0</td></tr>
</tbody></table>

<h2>Enums</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/input/action-event-kind">Input::ActionEventKind</a></td><td>Describes a change in the pressed state of an action binding. D2RLoader sets it for the action callback.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/input/action-result">Input::ActionResult</a></td><td>The plugin returns this value to say whether it consumed an action press. D2RLoader ignores the value for releases.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/input/binding-slot">Input::BindingSlot</a></td><td>Selects one of the two keyboard bindings for a registered action.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/input/key">Input::Key</a> <span class="d2rl-native" title="Native (D2R)">D2R</span></td><td>Names the stable Windows virtual-key values that D2R uses. D2RLoader uses them for action bindings. D2R's private modifier encoding is not part of the plugin ABI.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/input/key-event-kind">Input::KeyEventKind</a></td><td>Describes the direction of a key event. D2RLoader sets it for the listener callback.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/input/key-event-result">Input::KeyEventResult</a></td><td>The plugin returns this value to say whether its listener consumed a key event.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/input/modifier">Input::Modifier</a></td><td>Selects the optional modifier for a keyboard binding. The Controls menu supports no modifier or exactly one.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/input/result">Input::Result</a></td><td>Reports the outcome of an InputService call. D2RLoader returns one of these values.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Callback types</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/input/action-callback">Input::ActionCallback</a></td><td>Receives an action press or release for a binding on the local client.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/input/key-listener-callback">Input::KeyListenerCallback</a></td><td>Receives a local keyboard event before action dispatch on the listener path.</td><td>0.4.0</td></tr>
</tbody></table>

<h2>Handles</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Input::ActionHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a registered input action. D2RLoader assigns it. InvalidHandle (zero) identifies no action.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-type">Input::KeyListenerHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a registered key listener. D2RLoader assigns it. InvalidKeyListenerHandle (zero) identifies no listener.</td><td>0.4.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

