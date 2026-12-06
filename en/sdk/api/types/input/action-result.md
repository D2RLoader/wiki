---
title: Input::ActionResult
description: >-
  The plugin returns this value to say whether it consumed an action press.
  D2RLoader ignores the value for releases.
published: true
date: '2026-12-06T23:08:45.068Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:45.068Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/input.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Ignored</span></td><td>0</td><td>Lets D2RLoader continue to dispatch the press.</td></tr>
<tr><td><span class="d2rl-type">Handled</span></td><td>1</td><td>Stops further dispatch of the press on this input path.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/input/action-callback">Input::ActionCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/input">All types of D2RLPlugin/input.h</a></p>

