---
title: ClientCommands::DebugDataRequestCommand
description: >-
  Requests debug data about the host game. The host answers only when its debug
  tools are on.
published: true
date: '2026-12-06T23:08:28.290Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:28.290Z'
---

<div class="d2rl-tags"><span>Struct</span><span>Native (D2R)</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/client_commands.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">opcode</span></td><td><span class="d2rl-type">uint8_t</span></td><td>DebugDataRequestOpcode (0x62), at byte offset 0x00.</td></tr>
<tr><td><span class="d2rl-name">category</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The debug data category at byte offset 0x01. D2RLoader drops a category above 3 and sets the event's Dropped flag.</td></tr>
<tr><td><span class="d2rl-name">argument1</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The first category argument, at byte offset 0x05. In category 3 it is signed, and D2RLoader drops values below -2.</td></tr>
<tr><td><span class="d2rl-name">argument2</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The second argument, at byte offset 0x09. Its meaning depends on category.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/client-commands">All types of D2RLPlugin/client_commands.h</a></p>

