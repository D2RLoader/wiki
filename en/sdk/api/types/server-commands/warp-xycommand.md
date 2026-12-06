---
title: ServerCommands::WarpXYCommand
description: >-
  Tells the client to move a unit to a tile without walking. The game calls this
  a warp. The command has 11 bytes.
published: true
date: '2026-12-06T23:09:15.039Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:15.039Z'
---

<div class="d2rl-tags"><span>Struct</span><span>Native (D2R)</span><span>Since SDK 0.5.0</span><span>D2RLPlugin/server_commands.h</span></div>

<p>The client ignores the command if the unit is already on the destination tile. Example: unitType 1, unitId 0x2A, x 5120, y 5730, and flags 0 move that monster to tile (5120, 5730).</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">opcode</span></td><td><span class="d2rl-type">uint8_t</span></td><td>WarpXYOpcode (0x15), at byte offset 0x00.</td></tr>
<tr><td><span class="d2rl-name">unitType</span></td><td><span class="d2rl-type">uint8_t</span></td><td>The game unit type at byte offset 0x01. Zero is a player and 1 is a monster. D2RLoader drops a type above 5 and sets the Dropped flag on the event.</td></tr>
<tr><td><span class="d2rl-name">unitId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game unit ID at byte offset 0x02. The client ignores the command when it finds no unit with this type and ID.</td></tr>
<tr><td><span class="d2rl-name">x</span></td><td><span class="d2rl-type">uint16_t</span></td><td>The destination tile's X coordinate, at byte offset 0x06.</td></tr>
<tr><td><span class="d2rl-name">y</span></td><td><span class="d2rl-type">uint16_t</span></td><td>The destination tile's Y coordinate, at byte offset 0x08.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint8_t</span></td><td>The movement options at byte offset 0x0A. See WarpXYRefreshLocalView and WarpXYMovePathTarget.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/server-commands">All types of D2RLPlugin/server_commands.h</a></p>

