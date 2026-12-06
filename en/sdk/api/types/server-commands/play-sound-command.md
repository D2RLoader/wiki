---
title: ServerCommands::PlaySoundCommand
description: Tells the client to play a sound from a unit. The command has 8 bytes.
published: true
date: '2026-12-06T23:09:14.901Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:14.901Z'
---

<div class="d2rl-tags"><span>Struct</span><span>Native (D2R)</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/server_commands.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">opcode</span></td><td><span class="d2rl-type">uint8_t</span></td><td>PlaySoundOpcode (0x2C), at byte offset 0x00.</td></tr>
<tr><td><span class="d2rl-name">unitType</span></td><td><span class="d2rl-type">uint8_t</span></td><td>The game type of the unit that makes the sound, at byte offset 0x01. Zero is a player.</td></tr>
<tr><td><span class="d2rl-name">unitId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game unit ID of the source of the sound, at byte offset 0x02.</td></tr>
<tr><td><span class="d2rl-name">soundId</span></td><td><span class="d2rl-type">uint16_t</span></td><td>The game sound ID to play, at byte offset 0x06.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/server-commands">All types of D2RLPlugin/server_commands.h</a></p>

