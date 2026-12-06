---
title: Lifecycle::CharacterCreatedCallback
description: >-
  Receives a new character during server setup. D2RLoader does not send this
  event for a loaded character.
published: true
date: '2026-12-06T23:08:57.797Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:57.797Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> Lifecycle::CharacterCreatedCallback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/character-created-event">const CharacterCreatedEvent*</a> event, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Called on the game thread</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/lifecycle_events.h</span></div>

<p>D2RLoader calls the listener inline after D2R gives the charstats.txt start items and before the first save. ItemService changes and InventoryService quantity and durability changes reach the client when the character joins, together with the charstats.txt start items. The character has no room yet. Creating an item with a Ground destination returns Unavailable.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the character-created listener.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/character-created-event">const CharacterCreatedEvent*</a> event<br>The new character and its player handle for this plugin. The event pointer is valid only during the call.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer supplied in CharacterCreatedListener. It may be null.</div></div>
</div>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/lifecycle-events/character-created-listener">Lifecycle::CharacterCreatedListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/lifecycle-events">All types of D2RLPlugin/lifecycle_events.h</a></p>

