---
title: ClientCommands::StatChangeCommand
description: Requests that the host spend the player's free stat points on one base stat.
published: true
date: '2026-12-06T23:08:28.830Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:28.830Z'
---

<div class="d2rl-tags"><span>Struct</span><span>Native (D2R)</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/client_commands.h</span></div>

<p>Example: statId 3 and countMinusOne 4 ask for 5 points of Vitality.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">opcode</span></td><td><span class="d2rl-type">uint8_t</span></td><td>StatChangeOpcode (0x3A), at byte offset 0x00.</td></tr>
<tr><td><span class="d2rl-name">statId</span></td><td><span class="d2rl-type">uint16_t</span></td><td>The base stat at byte offset 0x01. Use 0 for Strength, 1 for Energy, 2 for Dexterity, or 3 for Vitality. Any other value spends no points.</td></tr>
<tr><td><span class="d2rl-name">countMinusOne</span></td><td><span class="d2rl-type">uint16_t</span></td><td>The requested point count minus one, at byte offset 0x03. Zero requests one point and 65,535 requests 65,536. The host stops when it cannot spend another point, for example when no free points remain.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/client-commands">All types of D2RLPlugin/client_commands.h</a></p>

