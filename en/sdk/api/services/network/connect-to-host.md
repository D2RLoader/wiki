---
title: NetworkService.connectToHost
description: Connects a channel to the host of the current game.
published: true
date: '2026-12-06T23:08:13.505Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:13.505Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> connectToHost( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>UI or game thread</span><span>After load</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/network.h</span></div>

<p>Local games and TCP/IP hosts connect within the same process. A TCP/IP client starts a handshake. Read the result with getChannelInfo or the connection state callback. Retry after a timeout or HostUnavailable. A compatibility token mismatch is reported as a Rejected connection with the reason Incompatible.</p>

<p>Call on the UI thread or the game thread. D2RLoader does not check the calling thread. The packet functions of the game have no lock, and the game may end the process when a different thread calls them.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle</a> handle<br>The channel to connect.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The channel is connected, or D2RLoader accepted a TCP/IP connection request for sending.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The channel is not active, or the last TCP/IP request is pending and its retry delay is not over. Wait 500 milliseconds between attempts.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>No supported session is ready, or the session is ending. This also applies if D2RLoader could not prepare or send the connection request.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No channel has this handle.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The channel belongs to another plugin.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null or handle is InvalidChannelHandle.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get a live lease for the plugin.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a structured exception during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/network">All functions of NetworkService</a></p>

