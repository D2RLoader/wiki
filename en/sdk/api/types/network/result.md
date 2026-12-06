---
title: Network::Result
description: >-
  Reports the result of a NetworkService call. A successful send does not
  confirm delivery to a callback.
published: true
date: '2026-12-06T23:09:05.638Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:05.638Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/network.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>D2RLoader completed or accepted the operation.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>A required argument is missing or an input fails validation.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>2</td><td>The operation is not supported. The current NetworkService does not return this value.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>3</td><td>The service could not complete the operation, for example because the session is not ready or a send failed.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>4</td><td>The plugin ID, load scope, and local channel ID already identify a registered channel.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>5</td><td>The channel, observer, or wrapper handle has no matching registration.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>6</td><td>The operation cannot run now, for example while a connection request is in its retry delay.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>7</td><td>D2RLoader could not obtain access for the plugin, or the operation requires an active channel or plugin.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>8</td><td>The registration belongs to another plugin, or the peer belongs to another channel.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>9</td><td>The peer handle no longer identifies a connection in the current session.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>10</td><td>D2RLoader caught a fault during the call, for example while reading plugin data or writing a result.</td></tr>
<tr><td><span class="d2rl-type">PayloadTooLarge</span></td><td>11</td><td>The message has more than MaxPayloadSize bytes. D2RLoader sends nothing.</td></tr>
<tr><td><span class="d2rl-type">NotConnected</span></td><td>12</td><td>The required channel connection or peer is not available in the current session.</td></tr>
<tr><td><span class="d2rl-type">WrongRole</span></td><td>13</td><td>The current game session does not have the host role that the operation requires.</td></tr>
<tr><td><span class="d2rl-type">Incompatible</span></td><td>14</td><td>The operation is incompatible. The current NetworkService does not return this value. A channel token mismatch is reported as RejectionReason::Incompatible instead.</td></tr>
<tr><td><span class="d2rl-type">RateLimited</span></td><td>15</td><td>The message would exceed the channel's message count or byte limit.</td></tr>
<tr><td><span class="d2rl-type">LimitReached</span></td><td>16</td><td>An observer or wrapper registration would exceed a limit. observeClientCommands checks MaxClientCommandObserversPerPlugin and MaxClientCommandObservers. observeServerCommands checks MaxServerCommandObserversPerPlugin and MaxServerCommandObservers. wrapClientCommand checks MaxClientCommandWrappersPerOpcode and MaxClientCommandWrappers. wrapServerCommand checks MaxServerCommandWrappersPerOpcode and MaxServerCommandWrappers. wrapOutgoingClientCommand checks MaxOutgoingClientCommandWrappersPerOpcode and MaxOutgoingClientCommandWrappers. <span class="d2rl-since">Since SDK 0.4.0</span></td></tr>
<tr><td><span class="d2rl-type">AlreadyRegistered</span></td><td>17</td><td>The plugin already has a wrapper of this kind for the opcode. Remove it before registering a replacement. This applies to wrapClientCommand, wrapServerCommand, and wrapOutgoingClientCommand. <span class="d2rl-since">Since SDK 0.4.0</span></td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/network/connect-to-host">NetworkService.connectToHost</a></li>
<li><a href="/en/sdk/api/services/network/get-channel-info">NetworkService.getChannelInfo</a></li>
<li><a href="/en/sdk/api/services/network/get-peer-player">NetworkService.getPeerPlayer</a></li>
<li><a href="/en/sdk/api/services/network/observe-client-commands">NetworkService.observeClientCommands</a></li>
<li><a href="/en/sdk/api/services/network/observe-server-commands">NetworkService.observeServerCommands</a></li>
<li><a href="/en/sdk/api/services/network/register-channel">NetworkService.registerChannel</a></li>
<li><a href="/en/sdk/api/services/network/send-to-client">NetworkService.sendToClient</a></li>
<li><a href="/en/sdk/api/services/network/send-to-host">NetworkService.sendToHost</a></li>
<li><a href="/en/sdk/api/services/network/unobserve-client-commands">NetworkService.unobserveClientCommands</a></li>
<li><a href="/en/sdk/api/services/network/unobserve-server-commands">NetworkService.unobserveServerCommands</a></li>
<li><a href="/en/sdk/api/services/network/unregister-channel">NetworkService.unregisterChannel</a></li>
<li><a href="/en/sdk/api/services/network/unwrap-client-command">NetworkService.unwrapClientCommand</a></li>
<li><a href="/en/sdk/api/services/network/unwrap-outgoing-client-command">NetworkService.unwrapOutgoingClientCommand</a></li>
<li><a href="/en/sdk/api/services/network/unwrap-server-command">NetworkService.unwrapServerCommand</a></li>
<li><a href="/en/sdk/api/services/network/wrap-client-command">NetworkService.wrapClientCommand</a></li>
<li><a href="/en/sdk/api/services/network/wrap-outgoing-client-command">NetworkService.wrapOutgoingClientCommand</a></li>
<li><a href="/en/sdk/api/services/network/wrap-server-command">NetworkService.wrapServerCommand</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

