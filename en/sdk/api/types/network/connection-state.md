---
title: Network::ConnectionState
description: Describes the local client's connection to the host on one registered channel.
published: true
date: '2026-12-06T23:09:04.313Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:04.313Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/network.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Disconnected</span></td><td>0</td><td>There is no connection or pending request. This is the initial state.</td></tr>
<tr><td><span class="d2rl-type">Connecting</span></td><td>1</td><td>A TCP/IP connection request awaits a reply from the host.</td></tr>
<tr><td><span class="d2rl-type">Connected</span></td><td>2</td><td>The in-process or TCP/IP connection is ready for plugin messages.</td></tr>
<tr><td><span class="d2rl-type">Rejected</span></td><td>3</td><td>The host refused the request, or D2RLoader could not complete the connection attempt.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/channel-info">Network::ChannelInfo</a></li>
<li><a href="/en/sdk/api/types/network/connection-event">Network::ConnectionEvent</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

