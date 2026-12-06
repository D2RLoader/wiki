---
title: NetworkService
description: The 17 functions of NetworkService, declared in D2RLPlugin/network.h.
published: true
date: '2026-12-06T23:08:13.366Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:13.366Z'
---

<table class="d2rl-functions"><thead><tr><th>Function</th><th>What it does</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/network/connect-to-host">connectToHost</a></td><td>Connects a channel to the host of the current game.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/network/get-channel-info">getChannelInfo</a></td><td>Reads the channel state, the local client's connection state, and the reason for a rejection.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/network/get-peer-player">getPeerPlayer</a></td><td>Finds the host's player unit for a connected peer and returns a player handle for your plugin.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/network/observe-client-commands">observeClientCommands</a></td><td>Registers a read-only observer for selected client commands on the host.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/network/observe-server-commands">observeServerCommands</a></td><td>Registers a read-only observer for selected server commands on the game client.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/network/register-channel">registerChannel</a></td><td>Registers a private message channel for local and TCP/IP games. It becomes active after the plugin loads.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/network/send-to-client">sendToClient</a></td><td>Sends one plugin message from the host to a connected peer.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/network/send-to-host">sendToHost</a></td><td>Sends one plugin message to the host on a connected channel.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/network/unobserve-client-commands">unobserveClientCommands</a></td><td>Removes a client command observer and waits for its callback to finish if it runs on another thread.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/network/unobserve-server-commands">unobserveServerCommands</a></td><td>Removes a server command observer and waits for its callback to finish if it runs on another thread.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/network/unregister-channel">unregisterChannel</a></td><td>Removes a channel and closes its connections.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/network/unwrap-client-command">unwrapClientCommand</a></td><td>Removes a client command wrapper and waits for its callback to finish if it runs on another thread.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/network/unwrap-outgoing-client-command">unwrapOutgoingClientCommand</a> <span class="d2rl-new">NEW</span></td><td>Removes an outgoing client command wrapper and waits for its callback to finish if it runs on another thread.</td><td>0.5.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/network/unwrap-server-command">unwrapServerCommand</a></td><td>Removes a server command wrapper and waits for its callback to finish if it runs on another thread.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/network/wrap-client-command">wrapClientCommand</a></td><td>Adds a wrapper to one client command on the host. The wrapper can run the next layer or stop the command.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/network/wrap-outgoing-client-command">wrapOutgoingClientCommand</a> <span class="d2rl-new">NEW</span></td><td>Adds a wrapper to one client command on the client that sends it. The wrapper can run the next layer or stop the command.</td><td>0.5.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/network/wrap-server-command">wrapServerCommand</a></td><td>Adds a wrapper to one server command on the game client. The wrapper can run the next layer or stop the handler.</td><td>0.4.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">The types of D2RLPlugin/network.h</a></p>

