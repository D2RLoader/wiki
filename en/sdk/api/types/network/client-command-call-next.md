---
title: Network::ClientCommandCallNext
description: >-
  Runs the next host-side wrapper layer or the base handler. D2RLoader lets each
  wrapper do this once per command.
published: true
date: '2026-12-06T23:09:02.504Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:02.504Z'
---

<div class="d2rl-signature"><span class="d2rl-type">int64_t</span> Network::ClientCommandCallNext( <a class="d2rl-type" href="/en/sdk/api/types/network/client-command-request">const ClientCommandRequest*</a> request )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Called on the game thread</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/network.h</span></div>

<p>Call it during the wrapper callback on that callback's thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/client-command-request">const ClientCommandRequest*</a> request<br>The request received by the current wrapper callback. Do not keep it after the callback returns.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">int64_t</span> <br>The result of the next layer or ClientCommandCallNextError if D2RLoader did not run it. A second call, a request for a different layer, or a call outside the active callback cannot run the next layer.</div></div>
</div>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/client-command-request">Network::ClientCommandRequest</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

