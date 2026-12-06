---
title: NetworkService.getChannelInfo
description: >-
  Reads the channel state, the local client's connection state, and the reason
  for a rejection.
published: true
date: '2026-12-06T23:08:13.657Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:13.657Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> getChannelInfo( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/network/channel-info">ChannelInfo*</a> info )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>UI or game thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/network.h</span></div>

<p>This call can refresh the session and run a connection state callback before it returns.</p>

<p>Call on the UI thread or the game thread. D2RLoader does not check the calling thread. The call reads the game session without a lock, and the callback runs on the calling thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle</a> handle<br>The channel to read.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/channel-info">ChannelInfo*</a> info<br>Receives the channel information. Set structSize to the buffer size in bytes, at least ChannelInfoRequiredSize.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>info contains the channel information up to the smaller of the supplied size and ChannelInfoSize.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No channel has this handle.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The channel belongs to another plugin.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or info is null, handle is InvalidChannelHandle, or structSize is too small.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get a cleanup lease for the plugin.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not complete the query.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>A structured exception occurred, for example because info is unreadable or unwritable.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/network">All functions of NetworkService</a></p>

