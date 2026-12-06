---
title: Network::ServerCommandCallNext
description: >-
  Runs the next server command wrapper layer or the client handler. Each wrapper
  can do this once per command.
published: true
date: '2026-12-06T23:09:05.848Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:05.848Z'
---

<div class="d2rl-signature"><span class="d2rl-type">int64_t</span> Network::ServerCommandCallNext( <a class="d2rl-type" href="/en/sdk/api/types/network/server-command-request">const ServerCommandRequest*</a> request )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Called on the game thread</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/network.h</span></div>

<p>Call it during the wrapper callback on that callback's thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/server-command-request">const ServerCommandRequest*</a> request<br>The request received by the current server command wrapper. Do not keep it after the callback returns.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">int64_t</span> <br>0 for the client handler or a lower layer that reports Done, and 1 for Rejected. A lower layer can also pass through its own result from callNext. ServerCommandCallNextError means this call did not run the next layer. This includes a second call, a request for a different layer, or a call outside the active callback.</div></div>
</div>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/server-command-request">Network::ServerCommandRequest</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

