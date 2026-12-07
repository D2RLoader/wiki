---
title: ExecuteConsoleCommand
description: >-
  Runs one command in the D2RLoader console. Cheats are on while the command
  runs.
published: true
date: '2026-12-07T01:38:18.286Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:10.868Z'
---

<div class="d2rl-signature"><span class="d2rl-type">bool</span> ExecuteConsoleCommand( <span class="d2rl-type">const char*</span> command )</div>

<div class="d2rl-tags"><span>Ordinal 14</span><span>UI thread</span><span>API v0.2.0</span><span>D2RLPlugin/core_exports.h</span></div>

<p>After the command, D2RLoader sets the cheat state back to its earlier value. The result tells only if D2RLoader gave the input to the console. It does not tell if the work of the command succeeded.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">const char*</span> command<br>A null-terminated text of 1 to 512 bytes (MaxConsoleCommandLength), with at least one character that is not a space.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">bool</span> <br>true if D2RLoader gave the input to the console. false if the call is not on the UI thread, command is null, empty, only spaces, or too long, the console does not exist, or the console did not handle the input.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/core-exports">The list of D2RCore exports</a></p>

