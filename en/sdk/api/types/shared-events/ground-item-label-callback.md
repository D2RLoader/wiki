---
title: SharedEvents::GroundItemLabelCallback
description: Edits the text or color of a ground item label before the game measures it.
published: true
date: '2026-12-06T23:09:15.946Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:15.946Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> SharedEvents::GroundItemLabelCallback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/shared-events/ground-item-label-event">GroundItemLabelEvent*</a> event, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Called on the UI thread</span><span>D2RLoader</span><span>Since SDK 0.5.0</span><span>D2RLPlugin/shared_events.h</span></div>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the listener.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/shared-events/ground-item-label-event">GroundItemLabelEvent*</a> event<br>The label event, including the current text and the writable replacement buffer. It is valid only during the callback.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer from GroundItemLabelListener, which can be null.</div></div>
</div>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/shared-events/ground-item-label-listener">SharedEvents::GroundItemLabelListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/shared-events">All types of D2RLPlugin/shared_events.h</a></p>

