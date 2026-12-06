---
title: Network::ServerCommandRequest
description: >-
  Describes a server command before the next client-side layer runs. D2RLoader
  builds the request on the stack.
published: true
date: '2026-12-06T23:09:06.855Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:06.855Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/network.h</span></div>

<p>The request and its bytes are valid only during the wrapper call. Copy what you need. There is no sender client ID because the host always sends these commands. The first version includes fields through callNextToken. Check structSize before reading a newer field.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes of the incoming server command request. D2RLoader sets it to ServerCommandRequestSize.</td></tr>
<tr><td><span class="d2rl-name">opcode</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The incoming server opcode, from 0x00 to 0xAE. It equals bytes[0].</td></tr>
<tr><td><span class="d2rl-name">size</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The length of this server command in bytes, including its opcode.</td></tr>
<tr><td><span class="d2rl-name">player</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a></td><td>The local client's player handle, owned by the plugin. Use it like the result of InventoryService getLocalPlayer on the game thread. Do not keep it after the command. Check for InvalidPlayerHandle when no local player exists or D2RLoader cannot create a handle, for example because the handle limit was reached. To identify a different unit that the command refers to, read its ID with a layout from server_commands.h.</td></tr>
<tr><td><span class="d2rl-name">bytes</span></td><td><span class="d2rl-type">const uint8_t*</span></td><td>A read-only view of size bytes. Never write to it. For a heartbeat (0x8F), bytes 13 to 16 already contain the client's tick count.</td></tr>
<tr><td><span class="d2rl-name">callNext</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/network/server-command-call-next">ServerCommandCallNext</a></td><td>Runs the next server command layer with this request. See ServerCommandCallNext for the call rules.</td></tr>
<tr><td><span class="d2rl-name">callNextToken</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The value D2RLoader uses to identify this active server command layer. Do not change it.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/server-command-call-next">Network::ServerCommandCallNext</a></li>
<li><a href="/en/sdk/api/types/network/server-command-wrapper">Network::ServerCommandWrapper</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

