---
title: Network::RejectionReason
description: Explains why a local channel connection failed or closed.
published: true
date: '2026-12-06T23:09:05.494Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:05.494Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/network.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">None</span></td><td>0</td><td>D2RLoader reports no failure or refusal for this state.</td></tr>
<tr><td><span class="d2rl-type">UnknownPlugin</span></td><td>1</td><td>The host has no channel registered for the requested plugin ID.</td></tr>
<tr><td><span class="d2rl-type">UnknownChannel</span></td><td>2</td><td>The host has a registration for the plugin and scope, but not for the requested local channel ID.</td></tr>
<tr><td><span class="d2rl-type">ScopeMismatch</span></td><td>3</td><td>The host knows the plugin ID but has no channel for it in the requested load scope.</td></tr>
<tr><td><span class="d2rl-type">Incompatible</span></td><td>4</td><td>The client and host registered different compatibility tokens for the same channel.</td></tr>
<tr><td><span class="d2rl-type">ProtocolMismatch</span></td><td>5</td><td>Indicates different channel protocol versions. The current loader discards frames of another protocol version.</td></tr>
<tr><td><span class="d2rl-type">HostUnavailable</span></td><td>6</td><td>D2RLoader could not send the request or a message, the request timed out, or the host could not assign a channel ID.</td></tr>
<tr><td><span class="d2rl-type">RegistrationClosed</span></td><td>7</td><td>The matching host registration was not active, or the host sent a close notice.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/channel-info">Network::ChannelInfo</a></li>
<li><a href="/en/sdk/api/types/network/connection-event">Network::ConnectionEvent</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

