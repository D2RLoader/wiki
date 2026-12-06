---
title: Network::HostMessageCallback
description: Receives a plugin message from a connected client on the host.
published: true
date: '2026-12-06T23:09:04.610Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:04.610Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> Network::HostMessageCallback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle</a> channel, <a class="d2rl-type" href="/en/sdk/api/types/network">PeerHandle</a> peer, <span class="d2rl-type">uint16_t</span> messageId, <span class="d2rl-type">const void*</span> data, <span class="d2rl-type">uint32_t</span> size, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Called on the UI or game thread</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/network.h</span></div>

<p>For an in-process peer, D2RLoader can call this function before sendToHost returns, on the same thread. For a remote peer, D2RLoader calls it while the host processes queued messages. D2RLoader does not check the calling thread of sendToHost.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the channel.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle</a> channel<br>The handle of the receiving channel.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/network">PeerHandle</a> peer<br>The sending peer's handle. Use it to reply with sendToClient.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">uint16_t</span> messageId<br>The plugin-defined message ID that the sender supplied.</div></div>
<div><span class="d2rl-n">5</span><div><span class="d2rl-type">const void*</span> data<br>The read-only payload. It is valid only during the call and can be null when size is zero.</div></div>
<div><span class="d2rl-n">6</span><div><span class="d2rl-type">uint32_t</span> size<br>The number of payload bytes, from zero to MaxPayloadSize.</div></div>
<div><span class="d2rl-n">7</span><div><span class="d2rl-type">void*</span> userData<br>The pointer supplied at channel registration. It may be null.</div></div>
</div>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/channel-registration">Network::ChannelRegistration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

