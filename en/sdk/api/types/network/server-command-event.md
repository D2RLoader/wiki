---
title: Network::ServerCommandEvent
description: >-
  Describes one server command that reached the client. D2RLoader builds this
  event on the stack for each observer call.
published: true
date: '2026-12-06T23:09:05.987Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:05.987Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/network.h</span></div>

<p>The event and its bytes are valid only during the call. Copy what you need. The event comes after dispatch, including any copy of a unit update that the client saves in the unit queue before running the handler. The first version includes fields through owner and flags. Check structSize before reading a newer field.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The event size in bytes. D2RLoader sets it to ServerCommandEventSize.</td></tr>
<tr><td><span class="d2rl-name">opcode</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's server opcode, from 0x00 to 0xAE. It equals bytes[0].</td></tr>
<tr><td><span class="d2rl-name">size</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of bytes in the server command, including its opcode byte.</td></tr>
<tr><td><span class="d2rl-name">bytes</span></td><td><span class="d2rl-type">const uint8_t*</span></td><td>The read-only server command. It contains size bytes. Never write to it. If the heartbeat (0x8F) reached the handler stage, bytes 13 to 16 contain the client's tick count, not the value that the host sent.</td></tr>
<tr><td><span class="d2rl-name">owner</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/network/server-command-owner">ServerCommandOwner</a></td><td>The owner of the client handler, or Plugin if a wrapper ran. If there was no handler, this is D2RLoader.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/network/server-command-flags">ServerCommandFlags</a></td><td>Whether the client treated the command as handled, dropped, or ignored.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/server-command-observer">Network::ServerCommandObserver</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

