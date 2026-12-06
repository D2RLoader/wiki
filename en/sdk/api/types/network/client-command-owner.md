---
title: Network::ClientCommandOwner
description: >-
  Identifies who handled an incoming client command, or who decided not to
  handle it.
published: true
date: '2026-12-06T23:09:03.416Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:03.416Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/network.h</span></div>

<p>Compare individual values with == and keep a default branch for future values.</p>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Native</span></td><td>1</td><td>The handler for the command belongs to the game.</td></tr>
<tr><td><span class="d2rl-type">D2RLoader</span></td><td>2</td><td>The handler belongs to D2RLoader, or D2RLoader dropped the command without a handler.</td></tr>
<tr><td><span class="d2rl-type">Plugin</span></td><td>3</td><td>At least one plugin wrapper ran. See wrapClientCommand.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/client-command-event">Network::ClientCommandEvent</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

