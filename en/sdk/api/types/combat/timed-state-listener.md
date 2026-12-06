---
title: Combat::TimedStateListener
description: >-
  Registers a listener for one or all timed states. The plugin fills this
  structure for registerTimedStateListener.
published: true
date: '2026-12-06T23:08:33.332Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:33.332Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. Set this field to TimedStateListenerSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Registration flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">priority</span></td><td><span class="d2rl-type">int32_t</span></td><td>The order among listeners that match a timed state. Higher values run first, and ties use registration order.</td></tr>
<tr><td><span class="d2rl-name">stateId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's ID of the state to receive. Use AnyState to receive every timed state.</td></tr>
<tr><td><span class="d2rl-name">callback</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/combat/timed-state-callback">TimedStateCallback</a></td><td>The function that receives matching timed states. It cannot be null.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>A plugin pointer passed to callback for each matching state. It can be null.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/combat/register-timed-state-listener">CombatService.registerTimedStateListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/combat">All types of D2RLPlugin/combat.h</a></p>

