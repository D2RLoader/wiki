---
title: NetworkService.unwrapOutgoingClientCommand
description: >-
  Removes an outgoing client command wrapper and waits for its callback to
  finish if it runs on another thread.
published: true
date: '2026-12-07T00:59:53.178Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:15.255Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> unwrapOutgoingClientCommand( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network">OutgoingClientCommandWrapperHandle</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>API v0.5.0</span><span>D2RLPlugin/network.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasNetworkServiceField(service, NetworkServiceUnwrapOutgoingClientCommandFieldEnd)</code> is true.</p>

<p>Do not hold a lock that the callback needs. A callback can remove itself without waiting. A command already in progress keeps its chain, but skips the removed wrapper if it has not started.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/network">OutgoingClientCommandWrapperHandle</a> handle<br>The wrapper to remove.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader removed the wrapper. It will not call it again.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No wrapper has this handle.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The wrapper belongs to another plugin.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null or handle is InvalidOutgoingClientCommandWrapperHandle.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get a cleanup lease for the plugin.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not complete the removal.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a structured exception during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/network">All functions of NetworkService</a></p>

