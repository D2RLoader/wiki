---
title: NetworkService.getPeerPlayer
description: >-
  Finds the host's player unit for a connected peer and returns a player handle
  for your plugin.
published: true
date: '2026-12-06T23:08:13.795Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:13.795Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> getPeerPlayer( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/network">PeerHandle</a> peer, <a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle*</a> player )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Game thread</span><span>After load</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/network.h</span></div>

<p>The peer may be a remote player. Keep the peer handle and schedule a host game callback to look up the player.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle</a> handle<br>The channel that owns the peer connection.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/network">PeerHandle</a> peer<br>The connected peer whose player you need.</div></div>
<div><span class="d2rl-n">4</span><div><a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle*</a> player<br>Receives the player handle. D2RLoader first writes InvalidPlayerHandle to this output.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>player has the handle of the connected player's server unit.</td></tr>
<tr><td><span class="d2rl-type">WrongRole</span></td><td>The session is neither a local game nor a host game.</td></tr>
<tr><td><span class="d2rl-type">NotConnected</span></td><td>The peer has no connection on this channel or no matching player in the current game.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call did not come from the game thread with a current game, or the channel is not active.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No channel has this handle.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The channel belongs to another plugin.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or player is null, handle is InvalidChannelHandle, or peer is InvalidPeerHandle.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get a live lease for the plugin, or the plugin is not active.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not create a handle for the player.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>A structured exception occurred, for example because player is unwritable.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/network">All functions of NetworkService</a></p>

