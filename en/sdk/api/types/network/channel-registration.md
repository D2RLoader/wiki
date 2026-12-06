---
title: Network::ChannelRegistration
description: >-
  Describes a private plugin channel. The plugin fills this structure before
  calling registerChannel.
published: true
date: '2026-12-06T23:09:02.202Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:02.202Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/network.h</span></div>

<p>Set reserved and reserved2 to zero. Supply at least one of hostMessage and clientMessage.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The registration size in bytes. Set it to ChannelRegistrationSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Channel registration flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">localChannelId</span></td><td><span class="d2rl-type">uint16_t</span></td><td>A nonzero channel ID within the plugin's load scope. D2RLoader combines it with the plugin ID and load scope, so two plugins can use the same local ID.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint16_t</span></td><td>Reserved for a later SDK release. Keep it zero.</td></tr>
<tr><td><span class="d2rl-name">reserved2</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for a later SDK release. Keep it zero.</td></tr>
<tr><td><span class="d2rl-name">compatibilityToken</span></td><td><span class="d2rl-type">uint64_t</span></td><td>A plugin-defined compatibility value. The client and host must supply exactly the same value for the channel.</td></tr>
<tr><td><span class="d2rl-name">hostMessage</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/network/host-message-callback">HostMessageCallback</a></td><td>Receives messages from clients on the host. Set it to null if the channel has no host message handler.</td></tr>
<tr><td><span class="d2rl-name">clientMessage</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/network/client-message-callback">ClientMessageCallback</a></td><td>Receives messages from the host on the local client. Set it to null if the channel has no client message handler.</td></tr>
<tr><td><span class="d2rl-name">connectionState</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/network/connection-state-callback">ConnectionStateCallback</a></td><td>Receives changes to the local client's connection. Set it to null to skip these notifications.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>A plugin pointer to pass unchanged to each channel callback. It may be null.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/network/register-channel">NetworkService.registerChannel</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

