---
title: Input::BindingSlot
description: Selects one of the two keyboard bindings for a registered action.
published: true
date: '2026-12-06T23:08:45.353Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:45.353Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/input.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Primary</span></td><td>0</td><td>Selects the primary binding, which D2RLoader tries first for this action.</td></tr>
<tr><td><span class="d2rl-type">Secondary</span></td><td>1</td><td>Selects the secondary binding, which D2RLoader tries if the primary did not consume the press.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/input/get-binding">InputService.getBinding</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/input">All types of D2RLPlugin/input.h</a></p>

