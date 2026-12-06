---
title: Types of server_commands.h
description: 'The types of D2RLPlugin/server_commands.h: 4 structs.'
published: true
date: '2026-12-06T23:09:14.457Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:14.457Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/server-commands/correct-path-command">ServerCommands::CorrectPathCommand</a> <span class="d2rl-native" title="Native (D2R)">D2R</span></td><td>Tells the client how to correct the local player's path. The command always has 206 bytes.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/server-commands/path-point">ServerCommands::PathPoint</a> <span class="d2rl-native" title="Native (D2R)">D2R</span></td><td>Holds one tile position that the host sends as part of a path correction.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/server-commands/play-sound-command">ServerCommands::PlaySoundCommand</a> <span class="d2rl-native" title="Native (D2R)">D2R</span></td><td>Tells the client to play a sound from a unit. The command has 8 bytes.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/server-commands/warp-xycommand">ServerCommands::WarpXYCommand</a> <span class="d2rl-native" title="Native (D2R)">D2R</span> <span class="d2rl-new">NEW</span></td><td>Tells the client to move a unit to a tile without walking. The game calls this a warp. The command has 11 bytes.</td><td>0.5.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

