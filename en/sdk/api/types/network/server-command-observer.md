---
title: Network::ServerCommandObserver
description: >-
  Observes a server command after the client finishes processing and counting
  it.
published: true
date: '2026-12-06T23:09:06.270Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:06.270Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> Network::ServerCommandObserver( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network/server-command-event">const ServerCommandEvent*</a> event, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Called on the game thread</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/network.h</span></div>

<p>D2RLoader calls the observer once per matching command, in command order. If plugins wrapped the opcode with wrapServerCommand, the observer runs after the whole chain. Return quickly. Do not wait for another thread, a lock, a file, or the network. The client waits for this call before it processes the next command. The callback may call unobserveServerCommands for its own handle.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the observer.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/server-command-event">const ServerCommandEvent*</a> event<br>The completed server command event. It cannot be null and is valid only during the call.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer supplied at observer registration. It may be null.</div></div>
</div>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/server-command-observer-registration">Network::ServerCommandObserverRegistration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

