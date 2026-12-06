---
title: Network::ClientCommandObserver
description: >-
  Observes a client command after the host finishes processing it, including
  commands that it drops or ignores.
published: true
date: '2026-12-06T23:09:02.974Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:02.974Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> Network::ClientCommandObserver( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network/client-command-event">const ClientCommandEvent*</a> event, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Called on the game thread</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/network.h</span></div>

<p>D2RLoader calls the observer once per matching command. If plugins wrapped the opcode with wrapClientCommand, the observer runs after the whole chain and sees its final result. Return quickly. Do not wait for another thread, a lock, a file, or the network. The host waits for this call before it processes the next command. The callback may call unobserveClientCommands for its own handle.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the observer.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/client-command-event">const ClientCommandEvent*</a> event<br>The completed command event. It cannot be null and is valid only during the call.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer supplied at observer registration. It may be null.</div></div>
</div>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/client-command-observer-registration">Network::ClientCommandObserverRegistration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

