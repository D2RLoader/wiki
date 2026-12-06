---
title: Network::ServerCommandWrapper
description: >-
  Wraps a server command before the next client-side layer runs. It can stop the
  handler but not the dispatcher's prepass.
published: true
date: '2026-12-06T23:09:07.031Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:07.031Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/network/server-command-outcome">ServerCommandOutcome</a> Network::ServerCommandWrapper( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network/server-command-request">const ServerCommandRequest*</a> request, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Called on the game thread</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/network.h</span></div>

<p>The callback may call unwrapServerCommand for its own handle. Do not keep the request or use callNext after this call.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the server command wrapper.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/server-command-request">const ServerCommandRequest*</a> request<br>The server command at this layer. It cannot be null and is valid only during the call.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer supplied at wrapper registration. It may be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/server-command-outcome">ServerCommandOutcome</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Done</span></td><td>D2RLoader reports 0 for this layer, even if it called callNext.</td></tr>
<tr><td><span class="d2rl-type">Rejected</span></td><td>D2RLoader reports 1. It marks the command as dropped if this layer did not call callNext.</td></tr>
<tr><td><span class="d2rl-type">PassThrough</span></td><td>D2RLoader reports the callNext result, or 0 if this layer did not call it.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/server-command-wrapper-registration">Network::ServerCommandWrapperRegistration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

