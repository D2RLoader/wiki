---
title: ServerCommands::CorrectPathCommand
description: >-
  Tells the client how to correct the local player's path. The command always
  has 206 bytes.
published: true
date: '2026-12-06T23:09:14.596Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:14.596Z'
---

<div class="d2rl-tags"><span>Struct</span><span>Native (D2R)</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/server_commands.h</span></div>

<p>A wrapper sees the command before D2RLoader checks pointCount. Validate the count before reading points. Example: with pointCount 3, the path uses points[0] through points[2] and ends at points[2].</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">opcode</span></td><td><span class="d2rl-type">uint8_t</span></td><td>CorrectPathOpcode (0x2B), at byte offset 0x00.</td></tr>
<tr><td><span class="d2rl-name">start</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/server-commands/path-point">PathPoint</a></td><td>The starting tile of the path, at byte offset 0x01.</td></tr>
<tr><td><span class="d2rl-name">pointCount</span></td><td><span class="d2rl-type">uint8_t</span></td><td>The number of entries used in points, at byte offset 0x05. Valid counts are 0 to MaxCorrectPathPoints (50). The byte can hold up to 255. D2RLoader drops a count above 50 and sets the Dropped flag on the event.</td></tr>
<tr><td><span class="d2rl-name">points</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/server-commands/path-point">PathPoint[50]</a></td><td>The path tiles start at byte offset 0x06. Only the first pointCount entries are used, after validation.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/server-commands">All types of D2RLPlugin/server_commands.h</a></p>

