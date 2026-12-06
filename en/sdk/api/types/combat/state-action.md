---
title: Combat::StateAction
description: >-
  Selects how D2RLoader applies a timed state. The listener can change this
  action. If a listener sets an unlisted action, D2RLoader ignores all edits
  from that call.
published: true
date: '2026-12-06T23:08:32.906Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:32.906Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Native</span></td><td>0</td><td>Apply the game rule. For an ordinary state from the same skill, the same level refreshes the duration and writes a changed value. A lower level is rejected. Otherwise, replace the state. For burn or poison, refresh only if the damage is at least the existing damage.</td></tr>
<tr><td><span class="d2rl-type">Reject</span></td><td>1</td><td>Do not apply the state. Do not call any later listeners.</td></tr>
<tr><td><span class="d2rl-type">UpdateExisting</span></td><td>2</td><td>Keep the existing state, if any, and update its value and duration. Without one, apply the state as with Native. For an ordinary state, zero duration keeps the existing expiry. Keep the existing level unless the listener changes it. For burn or poison, this action allows lower damage, but both damage and duration must be positive.</td></tr>
<tr><td><span class="d2rl-type">ReplaceExisting</span></td><td>3</td><td>Remove the existing state, if any, and create a new one.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/combat/timed-state-event">Combat::TimedStateEvent</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/combat">All types of D2RLPlugin/combat.h</a></p>

