---
title: Network::ClientCommandRequest
description: >-
  Describes a client command before the next host-side layer runs. D2RLoader
  builds the request on the stack.
published: true
date: '2026-12-06T23:09:03.553Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:03.553Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/network.h</span></div>

<p>The request and its bytes are valid only during the wrapper call. Copy what you need. The first version includes fields through callNextToken. Check structSize before reading a newer field.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes of the host-side wrapper request. D2RLoader sets it to ClientCommandRequestSize.</td></tr>
<tr><td><span class="d2rl-name">opcode</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The incoming client opcode, from 0 to 255. It equals bytes[0].</td></tr>
<tr><td><span class="d2rl-name">clientId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The sender's game client ID, or InvalidClientCommandClientId if no client ID is available.</td></tr>
<tr><td><span class="d2rl-name">size</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The length of the incoming command in bytes, including its opcode.</td></tr>
<tr><td><span class="d2rl-name">player</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a></td><td>The sending player's handle, owned by the plugin. Use it like the handle from getPeerPlayer on the game thread. Do not keep it after the command. Check for InvalidPlayerHandle, for example when too many handles exist.</td></tr>
<tr><td><span class="d2rl-name">bytes</span></td><td><span class="d2rl-type">const uint8_t*</span></td><td>A read-only view of the incoming command. It contains size bytes. Never write to it.</td></tr>
<tr><td><span class="d2rl-name">callNext</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/network/client-command-call-next">ClientCommandCallNext</a></td><td>Runs the next host-side layer with this request. See ClientCommandCallNext for the call rules.</td></tr>
<tr><td><span class="d2rl-name">callNextToken</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The value D2RLoader uses to identify this active host-side layer. Do not change it.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/client-command-call-next">Network::ClientCommandCallNext</a></li>
<li><a href="/en/sdk/api/types/network/client-command-wrapper">Network::ClientCommandWrapper</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

