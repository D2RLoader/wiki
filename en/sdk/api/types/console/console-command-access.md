---
title: ConsoleCommandAccess
description: >-
  Selects who can run a console command. The plugin sets this in
  ConsoleCommandRegistration.
published: true
date: '2026-12-06T23:08:33.624Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:33.624Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/console.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Any</span></td><td>0</td><td>Requires no host or operator permission. The scope rule still applies.</td></tr>
<tr><td><span class="d2rl-type">Host</span></td><td>1</td><td>Requires the host's server-side client, which has client ID zero.</td></tr>
<tr><td><span class="d2rl-type">Operator</span></td><td>2</td><td>Allows the host or a player whom D2RLoader recognizes as a cheat operator.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/console/console-command-registration">ConsoleCommandRegistration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/console">All types of D2RLPlugin/console.h</a></p>

