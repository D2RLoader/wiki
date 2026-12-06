---
title: Network::ChannelState
description: Describes the channel registration, separate from its connection to the host.
published: true
date: '2026-12-06T23:09:02.346Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:02.346Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/network.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Unknown</span></td><td>0</td><td>D2RLoader could not map the internal registration state to a public state.</td></tr>
<tr><td><span class="d2rl-type">Staged</span></td><td>1</td><td>D2RLoader accepted the registration during plugin loading but has not activated it.</td></tr>
<tr><td><span class="d2rl-type">Active</span></td><td>2</td><td>D2RLoader activated the registration. The channel can participate in connections.</td></tr>
<tr><td><span class="d2rl-type">Closing</span></td><td>3</td><td>D2RLoader is closing the registration. It no longer delivers new callbacks for it.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/channel-info">Network::ChannelInfo</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

