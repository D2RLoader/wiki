---
title: ConsoleCommandCallback
description: >-
  Runs a registered console command. D2RLoader calls it only while the plugin is
  active.
published: true
date: '2026-12-06T23:08:33.772Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:33.772Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/console/console-command-result">ConsoleCommandResult</a> ConsoleCommandCallback( <span class="d2rl-type">D2R::Game::Client*</span> client, <a class="d2rl-type" href="/en/sdk/api/types/console/console-command-context">const ConsoleCommandContext*</a> command, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Called on the UI or game thread</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/console.h</span></div>

<p>Local commands run on the UI thread. Commands that the host receives from a remote player run on the game thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">D2R::Game::Client*</span> client<br>The player's server-side game client. It can be null if no server-side client is available.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/console/console-command-context">const ConsoleCommandContext*</a> command<br>The input and plugin context. This pointer cannot be null and is valid only during the call.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer that the plugin supplied when it registered the command. It may be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/console/console-command-result">ConsoleCommandResult</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Handled</span></td><td>D2RLoader reports no command error.</td></tr>
<tr><td><span class="d2rl-type">InvalidArguments</span></td><td>D2RLoader shows the command usage if available, or reports invalid arguments.</td></tr>
<tr><td><span class="d2rl-type">Failed</span></td><td>D2RLoader reports that the command failed.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/console/console-command-registration">ConsoleCommandRegistration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/console">All types of D2RLPlugin/console.h</a></p>

