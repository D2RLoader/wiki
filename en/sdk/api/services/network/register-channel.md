---
title: NetworkService.registerChannel
description: >-
  Registers a private message channel for local and TCP/IP games. It becomes
  active after the plugin loads.
published: true
date: '2026-12-07T01:37:22.111Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:14.242Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> registerChannel( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network/channel-registration">const ChannelRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Load only</span><span>API v0.2.0</span><span>D2RLPlugin/network.h</span></div>

<p>D2RLoader identifies the channel by the plugin ID, load scope, and localChannelId. A remote host must register the same channel with the same compatibilityToken. Either message callback can be null, but not both, and the connection state callback is optional. Callback data is valid only during the callback, so copy what you need. The plugin ID must have 1 to 63 bytes.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/channel-registration">const ChannelRegistration*</a> registration<br>The channel settings. Set structSize to ChannelRegistrationSize. Set flags, reserved, and reserved2 to 0.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle*</a> handle<br>Receives the channel handle.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>handle has the new channel handle.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>This plugin ID and load scope already have a channel with this localChannelId.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>A pointer is null, structSize is too small, flags or a reserved field is not 0, localChannelId is 0, or both message callbacks are null. This also applies if the scope is not Mod or Global, or if D2RLoader could not copy the plugin ID.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The plugin is already active. Register the channel while the plugin loads.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get a live lease for the plugin.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not create or save the registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>A structured exception occurred, for example when reading registration or writing handle.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/network">All functions of NetworkService</a></p>

