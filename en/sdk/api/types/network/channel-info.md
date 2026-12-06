---
title: Network::ChannelInfo
description: >-
  Holds a channel snapshot. The plugin supplies the buffer size and D2RLoader
  fills the buffer in getChannelInfo.
published: true
date: '2026-12-06T23:09:02.041Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:02.041Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/network.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>On input, the buffer size in bytes, at least ChannelInfoRequiredSize. On output, this field contains ChannelInfoSize. D2RLoader writes up to the smaller of the supplied size and ChannelInfoSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Channel information flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">handle</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle</a></td><td>The handle assigned to the registration by registerChannel.</td></tr>
<tr><td><span class="d2rl-name">ownerGeneration</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The owner generation of the plugin instance that registered this channel.</td></tr>
<tr><td><span class="d2rl-name">compatibilityToken</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The compatibility token that the plugin supplied when it registered the channel.</td></tr>
<tr><td><span class="d2rl-name">localChannelId</span></td><td><span class="d2rl-type">uint16_t</span></td><td>The channel ID that the plugin supplied within its own load scope.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint16_t</span></td><td>Reserved for a later SDK release. Keep it zero.</td></tr>
<tr><td><span class="d2rl-name">state</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/network/channel-state">ChannelState</a></td><td>The current state of the channel registration, separate from the local connection state.</td></tr>
<tr><td><span class="d2rl-name">connectionState</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/network/connection-state">ConnectionState</a></td><td>The state of the local client's connection to the host on this channel.</td></tr>
<tr><td><span class="d2rl-name">rejectionReason</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/network/rejection-reason">RejectionReason</a></td><td>The reason the local connection failed or closed, or None if the state has no such reason.</td></tr>
<tr><td><span class="d2rl-name">reserved2</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for a later SDK release. Keep it zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/network/get-channel-info">NetworkService.getChannelInfo</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

