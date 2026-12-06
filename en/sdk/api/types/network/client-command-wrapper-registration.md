---
title: Network::ClientCommandWrapperRegistration
description: >-
  Describes a wrapper for one incoming client opcode. The plugin fills it before
  calling wrapClientCommand.
published: true
date: '2026-12-06T23:09:03.875Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:03.875Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/network.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The registration size in bytes. Set it to ClientCommandWrapperRegistrationSize.</td></tr>
<tr><td><span class="d2rl-name">opcode</span></td><td><span class="d2rl-type">uint32_t</span></td><td>A client opcode with a host handler, 0x01 to 0x63 or 0x65. Other opcodes give InvalidArgument. For example, set ClientCommands::DropGoldOpcode (0x47) to wrap gold drops.</td></tr>
<tr><td><span class="d2rl-name">callback</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/network/client-command-wrapper">ClientCommandWrapper</a></td><td>The function that wraps this command on the host. It cannot be null.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>A plugin pointer to pass to the host-side wrapper unchanged. It may be null.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/network/wrap-client-command">NetworkService.wrapClientCommand</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

