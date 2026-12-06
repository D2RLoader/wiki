---
title: Network::ServerCommandWrapperRegistration
description: >-
  Describes a client-side wrapper for one server opcode. The plugin fills it
  before calling wrapServerCommand.
published: true
date: '2026-12-06T23:09:07.198Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:07.198Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/network.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The registration size in bytes. Set it to ServerCommandWrapperRegistrationSize.</td></tr>
<tr><td><span class="d2rl-name">opcode</span></td><td><span class="d2rl-type">uint32_t</span></td><td>A server opcode with a client handler, from 0x00 to 0xAE. wrapServerCommand returns InvalidArgument for opcodes without a handler and for 0xAF and above, including game system messages and private D2RLoader messages. For example, set ServerCommands::CorrectPathOpcode (0x2B) to wrap path corrections.</td></tr>
<tr><td><span class="d2rl-name">callback</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/network/server-command-wrapper">ServerCommandWrapper</a></td><td>The function that wraps this server command on the client. It cannot be null.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>A plugin pointer to pass to the server command wrapper unchanged. It may be null.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/network/wrap-server-command">NetworkService.wrapServerCommand</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

