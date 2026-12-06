---
title: Network::ConnectionEvent
description: >-
  Reports a change in the local client's connection to the host. D2RLoader fills
  it for the connection callback.
published: true
date: '2026-12-06T23:09:04.181Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:04.181Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/network.h</span></div>

<p>The event is valid only during the callback.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this event in bytes. D2RLoader sets it to ConnectionEventSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Event flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">channel</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle</a></td><td>The handle of the channel whose connection state changed.</td></tr>
<tr><td><span class="d2rl-name">peer</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/network">PeerHandle</a></td><td>The local connection's peer handle, or InvalidPeerHandle when it is not connected.</td></tr>
<tr><td><span class="d2rl-name">state</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/network/connection-state">ConnectionState</a></td><td>The new connection state for the local client.</td></tr>
<tr><td><span class="d2rl-name">reason</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/network/rejection-reason">RejectionReason</a></td><td>The reason for the change if one is available, or None.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/connection-state-callback">Network::ConnectionStateCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

