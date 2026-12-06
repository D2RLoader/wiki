---
title: Network::OutgoingClientCommandWrapperRegistration
description: >-
  Describes a wrapper for one outgoing client opcode. The plugin fills it before
  calling wrapOutgoingClientCommand.
published: true
date: '2026-12-06T23:09:05.352Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:05.352Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.5.0</span><span>D2RLPlugin/network.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The registration size in bytes. Set it to OutgoingClientCommandWrapperRegistrationSize.</td></tr>
<tr><td><span class="d2rl-name">opcode</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The outgoing opcode must have a host handler. wrapOutgoingClientCommand returns InvalidArgument for other opcodes, including 0x00, 0x64, 0x66, and 0x67 and above. For example, set ClientCommands::AdvancedStashItemOpcode (0x63) to wrap Advanced Stash commands.</td></tr>
<tr><td><span class="d2rl-name">callback</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/network/outgoing-client-command-wrapper">OutgoingClientCommandWrapper</a></td><td>The function that runs before the next outgoing layer. It cannot be null.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>A plugin pointer to pass to the outgoing wrapper unchanged. It may be null.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/network/wrap-outgoing-client-command">NetworkService.wrapOutgoingClientCommand</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

