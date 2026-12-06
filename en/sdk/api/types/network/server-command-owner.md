---
title: Network::ServerCommandOwner
description: Identifies who handled a server command, or who decided not to handle it.
published: true
date: '2026-12-06T23:09:06.720Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:06.720Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/network.h</span></div>

<p>Compare individual values with == and keep a default branch for future values.</p>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Native</span></td><td>1</td><td>The client handler belongs to the game. It may have no work to do.</td></tr>
<tr><td><span class="d2rl-type">D2RLoader</span></td><td>2</td><td>D2RLoader owns the client handler or made the decision without one. This includes its empty replacement handlers.</td></tr>
<tr><td><span class="d2rl-type">Plugin</span></td><td>3</td><td>At least one plugin wrapper ran on the client. See wrapServerCommand.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/server-command-event">Network::ServerCommandEvent</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

