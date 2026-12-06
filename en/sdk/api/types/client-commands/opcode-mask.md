---
title: ClientCommands::OpcodeMask
description: Holds the opcodes a plugin selects. A zero-filled mask holds no opcode.
published: true
date: '2026-12-06T23:08:28.561Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:28.561Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/client_commands.h</span></div>

<p>Example: MakeOpcodeMask(DropGoldOpcode, StatChangeOpcode) holds 0x3A and 0x47.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">words</span></td><td><span class="d2rl-type">uint64_t[4]</span></td><td>Four words with one bit per opcode. Opcode N is bit (N % 64) of words[N / 64].</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/client-command-observer-registration">Network::ClientCommandObserverRegistration</a></li>
<li><a href="/en/sdk/api/types/network/server-command-observer-registration">Network::ServerCommandObserverRegistration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/client-commands">All types of D2RLPlugin/client_commands.h</a></p>

