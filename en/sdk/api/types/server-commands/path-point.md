---
title: ServerCommands::PathPoint
description: Holds one tile position that the host sends as part of a path correction.
published: true
date: '2026-12-06T23:09:14.753Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:14.753Z'
---

<div class="d2rl-tags"><span>Struct</span><span>Native (D2R)</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/server_commands.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">x</span></td><td><span class="d2rl-type">uint16_t</span></td><td>The tile's X coordinate, at byte offset 0x00.</td></tr>
<tr><td><span class="d2rl-name">y</span></td><td><span class="d2rl-type">uint16_t</span></td><td>The tile's Y coordinate, at byte offset 0x02.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/server-commands/correct-path-command">ServerCommands::CorrectPathCommand</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/server-commands">All types of D2RLPlugin/server_commands.h</a></p>

