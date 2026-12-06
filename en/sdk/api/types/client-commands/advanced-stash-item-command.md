---
title: ClientCommands::AdvancedStashItemCommand
description: >-
  Requests a change to the player's advanced stash, which holds gems, runes, and
  materials. The command has 25 bytes.
published: true
date: '2026-12-06T23:08:27.997Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:27.997Z'
---

<div class="d2rl-tags"><span>Struct</span><span>Native (D2R)</span><span>Since SDK 0.5.0</span><span>D2RLPlugin/client_commands.h</span></div>

<p>The game client sets param0, param1, and param2 to zero for a move from inventory. The host returns 1 for a refusal. Example: subcommand 1, itemId 412, stashId 90, and param0 1 ask to take one rune from stack 412 into the inventory.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">opcode</span></td><td><span class="d2rl-type">uint8_t</span></td><td>AdvancedStashItemOpcode (0x63), at byte offset 0x00.</td></tr>
<tr><td><span class="d2rl-name">subcommand</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The operation at byte offset 0x01. AdvancedStashMove (0) puts an item in the stash. AdvancedStashTakeOne (1) takes one item from a stack. AdvancedStashTakeMany (2) can take several. AdvancedStashMoveAll (3) moves all stacks from stashId into the advanced stash named by itemId.</td></tr>
<tr><td><span class="d2rl-name">itemId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The unit ID at byte offset 0x05. It names an item to move, an item stack to take from, or the MoveAll target stash.</td></tr>
<tr><td><span class="d2rl-name">stashId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The advanced stash unit ID at byte offset 0x09. The unit must exist, be an advanced stash, and belong to the sender.</td></tr>
<tr><td><span class="d2rl-name">param0</span></td><td><span class="d2rl-type">uint32_t</span></td><td>At byte offset 0x0D. For Move, this is the unit ID of the source page. For TakeOne or TakeMany, only the low byte counts. Use AdvancedStashTakeToInventory, AdvancedStashTakeToCube, AdvancedStashTakeToBelt, or any other value for the cursor. MoveAll does not read this field.</td></tr>
<tr><td><span class="d2rl-name">param1</span></td><td><span class="d2rl-type">uint32_t</span></td><td>At byte offset 0x11. For Move, this is the position on the source page, in the game's unpublished packed format. For TakeMany, this is the maximum number of items to take. TakeOne and MoveAll do not read this field.</td></tr>
<tr><td><span class="d2rl-name">param2</span></td><td><span class="d2rl-type">uint32_t</span></td><td>At byte offset 0x15. For Move, zero selects the player's inventory and any other value selects a shared stash page. TakeOne, TakeMany, and MoveAll do not read this field.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/client-commands">All types of D2RLPlugin/client_commands.h</a></p>

