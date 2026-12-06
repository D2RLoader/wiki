---
title: Input::Modifier
description: >-
  Selects the optional modifier for a keyboard binding. The Controls menu
  supports no modifier or exactly one.
published: true
date: '2026-12-06T23:08:46.365Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:46.365Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/input.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">None</span></td><td>0</td><td>Requires that Shift, Ctrl, and Alt are all up.</td></tr>
<tr><td><span class="d2rl-type">Shift</span></td><td>1</td><td>Requires Shift without Ctrl or Alt.</td></tr>
<tr><td><span class="d2rl-type">Control</span></td><td>2</td><td>Requires Ctrl without Shift or Alt.</td></tr>
<tr><td><span class="d2rl-type">Alt</span></td><td>3</td><td>Requires Alt without Shift or Ctrl.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/input/binding">Input::Binding</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/input">All types of D2RLPlugin/input.h</a></p>

