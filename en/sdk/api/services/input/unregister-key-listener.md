---
title: InputService.unregisterKeyListener
description: Removes a key listener that the plugin registered.
published: true
date: '2026-12-07T00:59:25.442Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:05.561Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/input/result">Result</a> unregisterKeyListener( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/input">KeyListenerHandle</a> listener )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Any thread</span><span>Any time</span><span>API v0.4.0</span><span>D2RLPlugin/input.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasInputServiceField(service, InputServiceUnregisterKeyListenerFieldEnd)</code> is true.</p>

<p>The call waits for callbacks for this listener to finish, unless the listener's callback is making the call.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/input">KeyListenerHandle</a> listener<br>The handle from registerKeyListener.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/input/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader removed the listener.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No registered listener has this handle.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The listener belongs to a different plugin instance.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null or listener is InvalidKeyListenerHandle.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not grant access to the plugin context for cleanup.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>An exception prevented D2RLoader from finishing the removal.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a structured exception during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/input">All functions of InputService</a></p>

