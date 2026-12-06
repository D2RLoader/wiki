---
title: Combat::ItemEffectCallback
description: >-
  Receives an item or skill effect before the handler runs. Set event.action to
  Skip to stop that handler call.
published: true
date: '2026-12-06T23:08:30.296Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:30.296Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> Combat::ItemEffectCallback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/combat/item-effect-event">ItemEffectEvent*</a> event, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Called on the game thread</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<p>Do not free units or start a new effect on the target during this call.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the listener. It cannot be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/combat/item-effect-event">ItemEffectEvent*</a> event<br>The handler call. It cannot be null. The event and its native pointers are valid only for this call.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer supplied in ItemEffectListener. It can be null.</div></div>
</div>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/combat/item-effect-listener">Combat::ItemEffectListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/combat">All types of D2RLPlugin/combat.h</a></p>

