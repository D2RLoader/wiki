---
title: NetworkService.observeServerCommands
description: >-
  Registers a read-only observer for selected server commands on the game
  client.
published: true
date: '2026-12-07T01:37:21.959Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:14.102Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> observeServerCommands( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network/server-command-observer-registration">const ServerCommandObserverRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/network">ServerCommandObserverHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Any thread</span><span>Any time</span><span>API v0.4.0</span><span>D2RLPlugin/network.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasNetworkServiceField(service, NetworkServiceObserveServerCommandsFieldEnd)</code> is true.</p>

<p>The client's game thread calls observers in registration order after command handling and statistics. The event can also report a dropped or ignored command, and an empty native handler can have owner D2RLoader. A local game has a client, but a dedicated host gets no events. The event and its bytes are valid only during the callback. Return quickly. D2RLoader removes the observer when the plugin unloads.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/server-command-observer-registration">const ServerCommandObserverRegistration*</a> registration<br>The opcode mask and callback. Set structSize to ServerCommandObserverRegistrationSize and flags to 0.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/network">ServerCommandObserverHandle*</a> handle<br>Receives the observer handle.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>handle has the new observer handle.</td></tr>
<tr><td><span class="d2rl-type">LimitReached</span></td><td>This plugin already has 8 server command observers, or all plugins together have 64.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>A pointer or the callback is null, structSize is too small, flags is not 0, or the opcode mask is empty or contains an opcode above 0xAE.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get a live lease for the plugin.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not create or save the observer.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>A structured exception occurred, for example when reading registration or writing handle.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/network">All functions of NetworkService</a></p>

