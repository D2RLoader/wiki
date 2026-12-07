---
title: NetworkService.wrapClientCommand
description: >-
  Adds a wrapper to one client command on the host. The wrapper can run the next
  layer or stop the command.
published: true
date: '2026-12-07T00:59:54.037Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:15.557Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> wrapClientCommand( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network/client-command-wrapper-registration">const ClientCommandWrapperRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/network">ClientCommandWrapperHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Any thread</span><span>Any time</span><span>API v0.4.0</span><span>D2RLPlugin/network.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasNetworkServiceField(service, NetworkServiceWrapClientCommandFieldEnd)</code> is true.</p>

<p>The host game thread runs wrappers in plugin load order, then calls the handler if the chain reaches it. A local game also has a host, but a remote client gets no calls. The request and its bytes are read-only and valid only during the callback. Call callNext at most once and only on that thread. Return PassThrough to keep the result of callNext. The host can retry a command, so the wrapper can see it again.</p>

<p>Return quickly, without waiting. A wrapper registered during load starts after the plugin loads, and D2RLoader removes it when the plugin unloads. D2RLoader logs the chain for the opcode when a wrapper is added or removed.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/client-command-wrapper-registration">const ClientCommandWrapperRegistration*</a> registration<br>The opcode and callback. Set structSize to ClientCommandWrapperRegistrationSize.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/network">ClientCommandWrapperHandle*</a> handle<br>Receives the wrapper handle.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>handle has the new wrapper handle.</td></tr>
<tr><td><span class="d2rl-type">AlreadyRegistered</span></td><td>This plugin already wraps this opcode. Remove that wrapper first.</td></tr>
<tr><td><span class="d2rl-type">LimitReached</span></td><td>This opcode already has 8 wrappers, or all plugins together have 64 client command wrappers.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>A pointer or the callback is null, structSize is too small, or the opcode has no handler. Use an opcode from 0x01 to 0x63, or 0x65.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get a live lease for the plugin.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not complete the registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>A structured exception occurred, for example when reading registration or writing handle.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/network">All functions of NetworkService</a></p>

