---
title: Input::Binding
description: >-
  Holds a keyboard shortcut. The plugin supplies defaults, and D2RLoader reports
  the current bindings.
published: true
date: '2026-12-06T23:08:45.200Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:45.200Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/input.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">key</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/input/key">Key</a></td><td>The main key, as a Windows virtual-key code used by D2R. Use Key::None for an unbound slot. Shift, Control, and Alt are not valid main keys for plugin actions.</td></tr>
<tr><td><span class="d2rl-name">modifier</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/input/modifier">Modifier</a></td><td>The single modifier that must be held with the key, or Modifier::None. Use Modifier::None if the slot is unbound.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/input/get-binding">InputService.getBinding</a></li>
<li><a href="/en/sdk/api/types/input/action-event">Input::ActionEvent</a></li>
<li><a href="/en/sdk/api/types/input/action-registration">Input::ActionRegistration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/input">All types of D2RLPlugin/input.h</a></p>

