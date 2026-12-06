---
title: ClientCommands::SetChronicleCosmeticsCommand
description: Requests that the host turn one Chronicle reward cosmetic on or off.
published: true
date: '2026-12-06T23:08:28.694Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:28.694Z'
---

<div class="d2rl-tags"><span>Struct</span><span>Native (D2R)</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/client_commands.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">opcode</span></td><td><span class="d2rl-type">uint8_t</span></td><td>SetChronicleCosmeticsOpcode (0x65), at byte offset 0x00.</td></tr>
<tr><td><span class="d2rl-name">stateId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game state at byte offset 0x01: 218 for backlight, 219 for footprints, or 220 for the portal. If the player has a Chronicle discovery context, the host returns 3 for any other state.</td></tr>
<tr><td><span class="d2rl-name">selectedValue</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The selection at byte offset 0x05. Zero turns the state off and any other value turns it on.</td></tr>
<tr><td><span class="d2rl-name">auxiliaryFlag</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The customization index at byte offset 0x09. Use 0 or 1. With a valid state, a larger value returns 3 and sets Dropped.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/client-commands">All types of D2RLPlugin/client_commands.h</a></p>

