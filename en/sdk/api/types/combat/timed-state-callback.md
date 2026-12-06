---
title: Combat::TimedStateCallback
description: >-
  Receives a proposed timed state before D2RLoader applies it. Change its value,
  duration, or action, or change the level of an ordinary state.
published: true
date: '2026-12-06T23:08:33.044Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:33.044Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> Combat::TimedStateCallback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/combat/timed-state-event">TimedStateEvent*</a> event, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Called on the game thread</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<p>Do not free units or start a new effect on the target during this call.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the listener. It cannot be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/combat/timed-state-event">TimedStateEvent*</a> event<br>The timed state event. It cannot be null. The event and its native pointers are valid only for this call.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer supplied in TimedStateListener. It can be null.</div></div>
</div>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/combat/timed-state-listener">Combat::TimedStateListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/combat">All types of D2RLPlugin/combat.h</a></p>

