---
title: ConsoleCommandScope
description: >-
  Selects whether a console command can run on a remote host. The plugin sets
  this in ConsoleCommandRegistration.
published: true
date: '2026-12-06T23:08:34.379Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:34.379Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/console.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">LocalOnly</span></td><td>0</td><td>Runs only where the local console submits the command. D2RLoader rejects requests from remote players.</td></tr>
<tr><td><span class="d2rl-type">RemoteAllowed</span></td><td>1</td><td>Lets a TCP/IP client send the command to its host instead of running it locally. The host must also register the command with RemoteAllowed and applies its own access rule.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/console/console-command-registration">ConsoleCommandRegistration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/console">All types of D2RLPlugin/console.h</a></p>

