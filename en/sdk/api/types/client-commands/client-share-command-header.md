---
title: ClientCommands::ClientShareCommandHeader
description: >-
  Starts the command that shares one player's data. The host stores the whole
  command and relays the data to other players.
published: true
date: '2026-12-07T01:37:34.129Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:28.149Z'
---

<div class="d2rl-tags"><span>Struct</span><span>Native (D2R)</span><span>API v0.4.0</span><span>D2RLPlugin/client_commands.h</span></div>

<p>The payload follows this three-byte header. D2RLoader accepts commands of 3 to 255 bytes in total. It drops a command outside that range or with a size other than 3 plus payloadLength, and sets the Dropped flag on the event.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">opcode</span></td><td><span class="d2rl-type">uint8_t</span></td><td>ClientShareOpcode (0x61), at byte offset 0x00.</td></tr>
<tr><td><span class="d2rl-name">shareType</span></td><td><span class="d2rl-type">uint8_t</span></td><td>The share type at byte offset 0x01. The game client sends 1. The host does not check this field.</td></tr>
<tr><td><span class="d2rl-name">payloadLength</span></td><td><span class="d2rl-type">uint8_t</span></td><td>The number of payload bytes after this header, at byte offset 0x02. It must equal the total size minus 3.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/client-commands">All types of D2RLPlugin/client_commands.h</a></p>

