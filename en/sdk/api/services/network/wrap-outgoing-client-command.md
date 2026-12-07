---
title: NetworkService.wrapOutgoingClientCommand
description: >-
  Adds a wrapper to one client command on the client that sends it. The wrapper
  can send or stop the command.
published: true
date: '2026-12-07T01:37:23.395Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:15.706Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> wrapOutgoingClientCommand( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network/outgoing-client-command-wrapper-registration">const OutgoingClientCommandWrapperRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/network">OutgoingClientCommandWrapperHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Any thread</span><span>Any time</span><span>API v0.5.0</span><span>D2RLPlugin/network.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasNetworkServiceField(service, NetworkServiceWrapOutgoingClientCommandFieldEnd)</code> is true.</p>

<p>A stopped command is not sent, but the game does not know this, and the state that it set for the command stays. The sending thread (the client's game thread) runs wrappers in plugin load order before the command leaves the client. A local game has a client, but a dedicated host gets no calls. A wrapper sees only a command that is really sent, and never D2RLoader's private messages. The request and its bytes are read-only and valid only during the callback. Call callNext at most once and only on that thread.</p>

<p>Return quickly, without waiting. A wrapper registered during load starts after the plugin loads, and D2RLoader removes it when the plugin unloads. D2RLoader logs the chain for the opcode when a wrapper is added or removed.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/outgoing-client-command-wrapper-registration">const OutgoingClientCommandWrapperRegistration*</a> registration<br>The opcode and callback. Set structSize to OutgoingClientCommandWrapperRegistrationSize.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/network">OutgoingClientCommandWrapperHandle*</a> handle<br>Receives the wrapper handle.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>handle has the new wrapper handle.</td></tr>
<tr><td><span class="d2rl-type">AlreadyRegistered</span></td><td>This plugin already wraps this opcode. Remove that wrapper first.</td></tr>
<tr><td><span class="d2rl-type">LimitReached</span></td><td>This opcode already has 8 wrappers, or all plugins together have 64 outgoing client command wrappers.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>A pointer or the callback is null, structSize is too small, or the opcode has no handler on the host.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get a live lease for the plugin.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not complete the registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>A structured exception occurred, for example when reading registration or writing handle.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/network">All functions of NetworkService</a></p>

