---
title: Network::ConnectionStateCallback
description: >-
  Receives a change in the local client's connection to the host, including an
  in-process connection on the host.
published: true
date: '2026-12-06T23:09:04.450Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:04.450Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> Network::ConnectionStateCallback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network/connection-event">const ConnectionEvent*</a> event, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Called on the UI or game thread</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/network.h</span></div>

<p>D2RLoader can call this function while it processes network traffic or a change to the game session. It can also call it before a NetworkService call such as getChannelInfo or connectToHost returns, on the same thread. D2RLoader does not check the calling thread of these calls.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the channel.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/connection-event">const ConnectionEvent*</a> event<br>The change in the local connection. It cannot be null and is valid only during the call.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer supplied at channel registration. It may be null.</div></div>
</div>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/channel-registration">Network::ChannelRegistration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

