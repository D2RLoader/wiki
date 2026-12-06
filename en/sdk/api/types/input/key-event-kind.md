---
title: Input::KeyEventKind
description: >-
  Describes the direction of a key event. D2RLoader sets it for the listener
  callback.
published: true
date: '2026-12-06T23:08:45.774Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:45.774Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/input.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Down</span></td><td>1</td><td>A key press. D2RLoader suppresses repeated presses for tracked virtual-key codes below 256.</td></tr>
<tr><td><span class="d2rl-type">Up</span></td><td>2</td><td>A key release. For tracked codes below 256, D2RLoader delivers it only if it tracked a press.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/input/key-event">Input::KeyEvent</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/input">All types of D2RLPlugin/input.h</a></p>

