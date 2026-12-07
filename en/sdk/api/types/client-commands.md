---
title: Types of client_commands.h
description: 'The types of D2RLPlugin/client_commands.h: 7 structs.'
published: true
date: '2026-12-07T01:37:33.859Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:27.862Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/client-commands/advanced-stash-item-command">ClientCommands::AdvancedStashItemCommand</a> <span class="d2rl-native" title="Native (D2R)">D2R</span> <span class="d2rl-new">NEW</span></td><td>Requests a change to the player's advanced stash, which holds gems, runes, and materials. The command has 25 bytes.</td><td>0.5.0</td></tr>
<tr><td><a href="/en/sdk/api/types/client-commands/client-share-command-header">ClientCommands::ClientShareCommandHeader</a> <span class="d2rl-native" title="Native (D2R)">D2R</span></td><td>Starts the command that shares one player's data. The host stores the whole command and relays the data to other players.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/client-commands/debug-data-request-command">ClientCommands::DebugDataRequestCommand</a> <span class="d2rl-native" title="Native (D2R)">D2R</span></td><td>Requests debug data about the host game. The host answers only when its debug tools are on.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/client-commands/drop-gold-command">ClientCommands::DropGoldCommand</a> <span class="d2rl-native" title="Native (D2R)">D2R</span></td><td>Requests that the host drop part or all of the player's carried gold on the ground.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/client-commands/opcode-mask">ClientCommands::OpcodeMask</a></td><td>Holds the opcodes a plugin selects. A zero-filled mask holds no opcode.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/client-commands/set-chronicle-cosmetics-command">ClientCommands::SetChronicleCosmeticsCommand</a> <span class="d2rl-native" title="Native (D2R)">D2R</span></td><td>Requests that the host turn one Chronicle reward cosmetic on or off.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/client-commands/stat-change-command">ClientCommands::StatChangeCommand</a> <span class="d2rl-native" title="Native (D2R)">D2R</span></td><td>Requests that the host spend the player's free stat points on one base stat.</td><td>0.4.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

