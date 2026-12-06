---
title: Input::ActionEvent
description: Holds an action press or release. D2RLoader fills it for the action callback.
published: true
date: '2026-12-06T23:08:44.646Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:44.646Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/input.h</span></div>

<p>The event is valid only during the callback.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. D2RLoader sets it to ActionEventSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Action event flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">action</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/input">ActionHandle</a></td><td>The handle that D2RLoader assigned to the action that received the press or release.</td></tr>
<tr><td><span class="d2rl-name">kind</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/input/action-event-kind">ActionEventKind</a></td><td>Whether the action binding became pressed or was released.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for a later SDK release. Keep it zero.</td></tr>
<tr><td><span class="d2rl-name">binding</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/input/binding">Binding</a></td><td>The current binding of the slot that triggered this event, even if releasing its modifier triggered the event.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/input/action-callback">Input::ActionCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/input">All types of D2RLPlugin/input.h</a></p>

