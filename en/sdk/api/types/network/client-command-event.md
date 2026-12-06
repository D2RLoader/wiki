---
title: Network::ClientCommandEvent
description: >-
  Describes one client command that reached the host. D2RLoader builds this
  event on the stack for each observer call.
published: true
date: '2026-12-06T23:09:02.662Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:02.662Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/network.h</span></div>

<p>The event and its bytes are valid only during the call. Copy what you need. The first version includes fields through flags. Check structSize before reading a newer field.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The event size in bytes. Read player only if HasClientCommandEventField(event, offsetof(ClientCommandEvent, player) + sizeof(PlayerHandle)) is true.</td></tr>
<tr><td><span class="d2rl-name">opcode</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's client opcode, from 0 to 255. It equals bytes[0].</td></tr>
<tr><td><span class="d2rl-name">clientId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The sender's game client ID, or InvalidClientCommandClientId if the host cannot identify the sender.</td></tr>
<tr><td><span class="d2rl-name">size</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of bytes in the client command, including its opcode byte.</td></tr>
<tr><td><span class="d2rl-name">bytes</span></td><td><span class="d2rl-type">const uint8_t*</span></td><td>The read-only client command. It contains size bytes. Never write to it.</td></tr>
<tr><td><span class="d2rl-name">result</span></td><td><span class="d2rl-type">int64_t</span></td><td>The handler or wrapper chain result that the host returns. See ClientCommandFlags.</td></tr>
<tr><td><span class="d2rl-name">owner</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/network/client-command-owner">ClientCommandOwner</a></td><td>The owner of the handler, or Plugin if any wrapper ran. If there was no handler, this is D2RLoader.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/network/client-command-flags">ClientCommandFlags</a></td><td>Whether the host treated the command as handled, dropped, or ignored.</td></tr>
<tr><td><span class="d2rl-name">player</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a></td><td>The sending player's handle. It belongs to the observing plugin. Use it like the handle from getPeerPlayer with ItemService and InventoryService on the game thread during the callback. Do not keep it after the command. Check for InvalidPlayerHandle. D2RLoader uses it when there is no handler or player data, or it cannot make a handle. This can happen when too many handles exist. <span class="d2rl-since">Since SDK 0.5.0</span> <span class="d2rl-new">NEW</span></td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/client-command-observer">Network::ClientCommandObserver</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

