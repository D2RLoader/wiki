---
title: Network::OutgoingClientCommandCallNext
description: >-
  Runs the next outgoing wrapper layer or the base sender. Each wrapper can do
  this once per command.
published: true
date: '2026-12-06T23:09:04.766Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:04.766Z'
---

<div class="d2rl-signature"><span class="d2rl-type">int64_t</span> Network::OutgoingClientCommandCallNext( <a class="d2rl-type" href="/en/sdk/api/types/network/outgoing-client-command-request">const OutgoingClientCommandRequest*</a> request )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Called on the game thread</span><span>D2RLoader</span><span>Since SDK 0.5.0</span><span>D2RLPlugin/network.h</span></div>

<p>Call it during the wrapper callback on that callback's thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/outgoing-client-command-request">const OutgoingClientCommandRequest*</a> request<br>The request received by the current outgoing wrapper. Do not keep it after the callback returns.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">int64_t</span> <br>0 for the base sender or a lower layer that reports Done, and 1 for Rejected. The base attempts the send but its result does not confirm delivery. A lower layer can also pass through its result from callNext. OutgoingClientCommandCallNextError means this call did not run the next layer. This includes a second call, a request for a different layer, or a call outside the active callback.</div></div>
</div>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/outgoing-client-command-request">Network::OutgoingClientCommandRequest</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

