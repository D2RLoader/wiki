---
title: ClientCommands::DropGoldCommand
description: >-
  Requests that the host drop part or all of the player's carried gold on the
  ground.
published: true
date: '2026-12-06T23:08:28.424Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:28.424Z'
---

<div class="d2rl-tags"><span>Struct</span><span>Native (D2R)</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/client_commands.h</span></div>

<p>The host returns 1 when it rejects the gold values in this command. Example: a player with 500 gold sends claimedGold 500 and amount 120. The host makes a gold pile of 120.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">opcode</span></td><td><span class="d2rl-type">uint8_t</span></td><td>DropGoldOpcode (0x47), at byte offset 0x00.</td></tr>
<tr><td><span class="d2rl-name">claimedGold</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The carried gold shown by the client, at byte offset 0x01. It must match the host's value for the player.</td></tr>
<tr><td><span class="d2rl-name">amount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The gold to drop, at byte offset 0x05. The minimum is 1. The maximum is the lower of claimedGold and 2,147,483,647.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/client-commands">All types of D2RLPlugin/client_commands.h</a></p>

