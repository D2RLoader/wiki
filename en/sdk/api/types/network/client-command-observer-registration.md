---
title: Network::ClientCommandObserverRegistration
description: >-
  Describes which incoming client commands to observe. The plugin fills it
  before calling observeClientCommands.
published: true
date: '2026-12-06T23:09:03.136Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:03.136Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/network.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The registration size in bytes. Set it to ClientCommandObserverRegistrationSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Client command observer flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">opcodes</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/client-commands/opcode-mask">ClientCommands::OpcodeMask</a></td><td>Selects the incoming client opcodes to observe. Select at least one, for example with ClientCommands::MakeOpcodeMask(0x3A, 0x47).</td></tr>
<tr><td><span class="d2rl-name">callback</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/network/client-command-observer">ClientCommandObserver</a></td><td>The function that receives each matching client command event. It cannot be null.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>A plugin pointer to pass to the host-side observer unchanged. It may be null.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/network/observe-client-commands">NetworkService.observeClientCommands</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

