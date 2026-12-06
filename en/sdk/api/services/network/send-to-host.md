---
title: NetworkService.sendToHost
description: Sends one plugin message to the host on a connected channel.
published: true
date: '2026-12-06T23:08:14.541Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:14.541Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> sendToHost( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle</a> handle, <span class="d2rl-type">uint16_t</span> messageId, <span class="d2rl-type">const void*</span> data, <span class="d2rl-type">uint32_t</span> size )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>UI or game thread</span><span>After load</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/network.h</span></div>

<p>D2RLoader copies the payload before the call returns. A remote message uses one packet. In the same process, the host message callback can run before the call returns.</p>

<p>Call on the UI thread or the game thread. D2RLoader does not check the calling thread. The packet functions of the game have no lock, and the game may end the process when a different thread calls them.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle</a> handle<br>The connected channel.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">uint16_t</span> messageId<br>The plugin-defined message ID.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">const void*</span> data<br>The payload. It can be null only if size is 0.</div></div>
<div><span class="d2rl-n">5</span><div><span class="d2rl-type">uint32_t</span> size<br>The payload size in bytes, from 0 to MaxPayloadSize (4,096).</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader accepted the message. This does not confirm that the host callback ran.</td></tr>
<tr><td><span class="d2rl-type">PayloadTooLarge</span></td><td>size exceeds MaxPayloadSize. D2RLoader sends nothing.</td></tr>
<tr><td><span class="d2rl-type">NotConnected</span></td><td>The channel has no host connection in the current game.</td></tr>
<tr><td><span class="d2rl-type">RateLimited</span></td><td>The message would exceed the traffic limit in bytes or messages. Send it again later.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The local network callback depth is already 2 or more.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No channel has this handle.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The channel belongs to another plugin.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null, handle is InvalidChannelHandle, or data is null for a nonempty payload.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get a live lease for the plugin, or the channel is not active.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The session is ending, or D2RLoader could not prepare or send the message.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>A structured exception occurred, for example because the payload is unreadable.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/network">All functions of NetworkService</a></p>

