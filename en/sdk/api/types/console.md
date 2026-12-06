---
title: Types of console.h
description: 'The types of D2RLPlugin/console.h: 2 structs, 4 enums, 1 callback type.'
published: true
date: '2026-12-06T23:08:33.473Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:33.473Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/console/console-command-context">ConsoleCommandContext</a></td><td>Holds the command input and the plugin context. D2RLoader fills this structure for the command callback.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/console/console-command-registration">ConsoleCommandRegistration</a></td><td>Describes a console command. The plugin fills this structure before it registers the command.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Enums</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/console/console-command-access">ConsoleCommandAccess</a></td><td>Selects who can run a console command. The plugin sets this in ConsoleCommandRegistration.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/console/console-command-result">ConsoleCommandResult</a></td><td>Reports how a console command ran. The plugin returns one of these values from its callback.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/console/console-command-scope">ConsoleCommandScope</a></td><td>Selects whether a console command can run on a remote host. The plugin sets this in ConsoleCommandRegistration.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/console/console-message-kind">ConsoleMessageKind</a></td><td>Selects how the console labels a message. The plugin passes one of these values to WriteConsoleMessage.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Callback types</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/console/console-command-callback">ConsoleCommandCallback</a></td><td>Runs a registered console command. D2RLoader calls it only while the plugin is active.</td><td>0.2.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

