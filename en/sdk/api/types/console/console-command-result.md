---
title: ConsoleCommandResult
description: >-
  Reports how a console command ran. The plugin returns one of these values from
  its callback.
published: true
date: '2026-12-06T23:08:34.235Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:34.235Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/console.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Handled</span></td><td>0</td><td>The command ran without an error for D2RLoader to report.</td></tr>
<tr><td><span class="d2rl-type">InvalidArguments</span></td><td>1</td><td>The arguments are invalid. D2RLoader shows the command usage if the plugin supplied it.</td></tr>
<tr><td><span class="d2rl-type">Failed</span></td><td>2</td><td>The command failed. D2RLoader reports the failure in the console.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/console/console-command-callback">ConsoleCommandCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/console">All types of D2RLPlugin/console.h</a></p>

