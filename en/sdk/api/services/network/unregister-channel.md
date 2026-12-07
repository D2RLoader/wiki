---
title: NetworkService.unregisterChannel
description: Removes a channel and closes its connections.
published: true
date: '2026-12-07T01:37:22.770Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:14.974Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> unregisterChannel( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>UI or game thread</span><span>Any time</span><span>API v0.2.0</span><span>D2RLPlugin/network.h</span></div>

<p>Outside a network callback, the call waits for running calls to the channel's callbacks to finish, so do not hold a lock that a callback needs. Inside a network callback, the removal does not wait. D2RLoader tries to notify remote peers, and Success does not confirm that they received the notice.</p>

<p>D2RLoader does not check the calling thread. The notice uses the packet functions of the game, which have no lock. The game may end the process when another thread calls them.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle</a> handle<br>The channel to remove.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader removed the channel.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No channel has this handle.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The channel belongs to another plugin.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null or handle is InvalidChannelHandle.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get a cleanup lease for the plugin.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not complete the removal.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a structured exception during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/network">All functions of NetworkService</a></p>

