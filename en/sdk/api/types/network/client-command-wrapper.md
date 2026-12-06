---
title: Network::ClientCommandWrapper
description: Wraps an incoming client command before the next host-side layer runs.
published: true
date: '2026-12-06T23:09:03.695Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:03.695Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/network/client-command-outcome">ClientCommandOutcome</a> Network::ClientCommandWrapper( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network/client-command-request">const ClientCommandRequest*</a> request, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Called on the game thread</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/network.h</span></div>

<p>The callback may call unwrapClientCommand for its own handle. Do not keep the request or use callNext after this call.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the host-side wrapper.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/client-command-request">const ClientCommandRequest*</a> request<br>The command at this layer. It cannot be null and is valid only during the call.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer supplied at wrapper registration. It may be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/client-command-outcome">ClientCommandOutcome</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Done</span></td><td>D2RLoader returns 0 for this layer, regardless of the result of callNext.</td></tr>
<tr><td><span class="d2rl-type">Rejected</span></td><td>D2RLoader returns 1. It marks the command as dropped if this layer did not call callNext.</td></tr>
<tr><td><span class="d2rl-type">PassThrough</span></td><td>D2RLoader preserves the callNext result. Without callNext, it returns 0 and logs once per wrapper.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/client-command-wrapper-registration">Network::ClientCommandWrapperRegistration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

