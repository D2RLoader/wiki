---
title: Input::KeyEvent
description: Holds a local keyboard event. D2RLoader fills it for the listener callback.
published: true
date: '2026-12-06T23:08:45.637Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:45.637Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/input.h</span></div>

<p>The event is valid only during the callback.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. D2RLoader sets it to KeyEventSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Key event flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">listener</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/input">KeyListenerHandle</a></td><td>The handle D2RLoader assigned to the listener that receives this event.</td></tr>
<tr><td><span class="d2rl-name">kind</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/input/key-event-kind">KeyEventKind</a></td><td>Whether the key was pressed or released.</td></tr>
<tr><td><span class="d2rl-name">virtualKey</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The Windows virtual-key code from D2R. It can be a code that the Key enum does not name. D2R reports left and right Shift, Ctrl, and Alt with the same code for each pair.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for a later SDK release. Keep it zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/input/key-listener-callback">Input::KeyListenerCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/input">All types of D2RLPlugin/input.h</a></p>

