---
title: Input::KeyEventResult
description: >-
  The plugin returns this value to say whether its listener consumed a key
  event.
published: true
date: '2026-12-06T23:08:45.916Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:45.916Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/input.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Continue</span></td><td>0</td><td>Lets D2RLoader offer the event to later listeners.</td></tr>
<tr><td><span class="d2rl-type">Block</span></td><td>1</td><td>Stops later listeners and marks the event consumed on the listener path.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/input/key-listener-callback">Input::KeyListenerCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/input">All types of D2RLPlugin/input.h</a></p>

