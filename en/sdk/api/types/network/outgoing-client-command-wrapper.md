---
title: Network::OutgoingClientCommandWrapper
description: >-
  Wraps a client command on the sending thread before the next layer can send it
  to the host.
published: true
date: '2026-12-06T23:09:05.186Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:05.186Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/network/outgoing-client-command-outcome">OutgoingClientCommandOutcome</a> Network::OutgoingClientCommandWrapper( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network/outgoing-client-command-request">const OutgoingClientCommandRequest*</a> request, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Called on the game thread</span><span>D2RLoader</span><span>Since SDK 0.5.0</span><span>D2RLPlugin/network.h</span></div>

<p>The callback may call unwrapOutgoingClientCommand for its own handle. Do not keep the request or use callNext after this call.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the outgoing wrapper.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/outgoing-client-command-request">const OutgoingClientCommandRequest*</a> request<br>The outgoing command at this layer. It cannot be null and is valid only during the call.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer supplied at wrapper registration. It may be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/outgoing-client-command-outcome">OutgoingClientCommandOutcome</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Done</span></td><td>D2RLoader reports 0 for this layer. If it did not call callNext, D2RLoader does not send the command.</td></tr>
<tr><td><span class="d2rl-type">Rejected</span></td><td>D2RLoader reports 1 for this layer. If it did not call callNext, D2RLoader does not send the command.</td></tr>
<tr><td><span class="d2rl-type">PassThrough</span></td><td>D2RLoader reports the callNext result. Without callNext, it reports 0 and does not send the command.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/outgoing-client-command-wrapper-registration">Network::OutgoingClientCommandWrapperRegistration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

