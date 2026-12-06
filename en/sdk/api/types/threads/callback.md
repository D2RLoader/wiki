---
title: Threads::Callback
description: Runs work that a plugin queued for a later UI or game update.
published: true
date: '2026-12-06T23:09:19.773Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:19.773Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> Threads::Callback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Called on the UI or game thread</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/threads.h</span></div>

<p>A callback queued by runOnUiThread runs on the local client's UI thread during a root widget update. A callback queued by runOnGameThread runs on the host's authoritative game thread during a game update. D2RLoader calls each queued entry at most once and discards it if the plugin unloads first. For game work, D2RLoader also discards an entry when its saved game runtime does not match the current runtime.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that queued the work.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">void*</span> userData<br>The pointer the plugin supplied when it queued the work. It can be null.</div></div>
</div>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/thread/run-on-game-thread">ThreadService.runOnGameThread</a></li>
<li><a href="/en/sdk/api/services/thread/run-on-ui-thread">ThreadService.runOnUiThread</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/threads">All types of D2RLPlugin/threads.h</a></p>

