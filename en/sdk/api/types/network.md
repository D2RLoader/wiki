---
title: Types of network.h
description: >-
  The types of D2RLPlugin/network.h: 13 structs, 11 enums, 11 callback types, 7
  handles.
published: true
date: '2026-12-06T23:09:01.800Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:01.800Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/network/channel-info">Network::ChannelInfo</a></td><td>Holds a channel snapshot. The plugin supplies the buffer size and D2RLoader fills the buffer in getChannelInfo.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/channel-registration">Network::ChannelRegistration</a></td><td>Describes a private plugin channel. The plugin fills this structure before calling registerChannel.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/client-command-event">Network::ClientCommandEvent</a></td><td>Describes one client command that reached the host. D2RLoader builds this event on the stack for each observer call.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/client-command-observer-registration">Network::ClientCommandObserverRegistration</a></td><td>Describes which incoming client commands to observe. The plugin fills it before calling observeClientCommands.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/client-command-request">Network::ClientCommandRequest</a></td><td>Describes a client command before the next host-side layer runs. D2RLoader builds the request on the stack.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/client-command-wrapper-registration">Network::ClientCommandWrapperRegistration</a></td><td>Describes a wrapper for one incoming client opcode. The plugin fills it before calling wrapClientCommand.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/connection-event">Network::ConnectionEvent</a></td><td>Reports a change in the local client's connection to the host. D2RLoader fills it for the connection callback.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/outgoing-client-command-request">Network::OutgoingClientCommandRequest</a> <span class="d2rl-new">NEW</span></td><td>Describes an outgoing client command before the sender runs. D2RLoader builds the request on the stack for each wrapper.</td><td>0.5.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/outgoing-client-command-wrapper-registration">Network::OutgoingClientCommandWrapperRegistration</a> <span class="d2rl-new">NEW</span></td><td>Describes a wrapper for one outgoing client opcode. The plugin fills it before calling wrapOutgoingClientCommand.</td><td>0.5.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/server-command-event">Network::ServerCommandEvent</a></td><td>Describes one server command that reached the client. D2RLoader builds this event on the stack for each observer call.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/server-command-observer-registration">Network::ServerCommandObserverRegistration</a></td><td>Describes which server commands the client observes. The plugin fills it before calling observeServerCommands.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/server-command-request">Network::ServerCommandRequest</a></td><td>Describes a server command before the next client-side layer runs. D2RLoader builds the request on the stack.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/server-command-wrapper-registration">Network::ServerCommandWrapperRegistration</a></td><td>Describes a client-side wrapper for one server opcode. The plugin fills it before calling wrapServerCommand.</td><td>0.4.0</td></tr>
</tbody></table>

<h2>Enums</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/network/channel-state">Network::ChannelState</a></td><td>Describes the channel registration, separate from its connection to the host.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/client-command-flags">Network::ClientCommandFlags</a></td><td>Describes what happened to an incoming client command.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/client-command-outcome">Network::ClientCommandOutcome</a></td><td>Selects the result of a host-side wrapper layer. The preceding layer receives this result from callNext.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/client-command-owner">Network::ClientCommandOwner</a></td><td>Identifies who handled an incoming client command, or who decided not to handle it.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/connection-state">Network::ConnectionState</a></td><td>Describes the local client's connection to the host on one registered channel.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/outgoing-client-command-outcome">Network::OutgoingClientCommandOutcome</a> <span class="d2rl-new">NEW</span></td><td>Selects the result of an outgoing client command wrapper layer. The sender returns no result of its own. D2RLoader gives the preceding layer a number from callNext so that it can tell what happened.</td><td>0.5.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/rejection-reason">Network::RejectionReason</a></td><td>Explains why a local channel connection failed or closed.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/result">Network::Result</a></td><td>Reports the result of a NetworkService call. A successful send does not confirm delivery to a callback.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/server-command-flags">Network::ServerCommandFlags</a></td><td>Describes what happened to a server command on the receiving client.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/server-command-outcome">Network::ServerCommandOutcome</a></td><td>Selects the result of a server command wrapper layer. The client handler returns no result of its own. D2RLoader gives the preceding layer a number from callNext so that it can tell what happened.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/server-command-owner">Network::ServerCommandOwner</a></td><td>Identifies who handled a server command, or who decided not to handle it.</td><td>0.4.0</td></tr>
</tbody></table>

<h2>Callback types</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/network/client-command-call-next">Network::ClientCommandCallNext</a></td><td>Runs the next host-side wrapper layer or the base handler. D2RLoader lets each wrapper do this once per command.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/client-command-observer">Network::ClientCommandObserver</a></td><td>Observes a client command after the host finishes processing it, including commands that it drops or ignores.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/client-command-wrapper">Network::ClientCommandWrapper</a></td><td>Wraps an incoming client command before the next host-side layer runs.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/client-message-callback">Network::ClientMessageCallback</a></td><td>Receives a plugin message from the host at the client end of a channel.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/connection-state-callback">Network::ConnectionStateCallback</a></td><td>Receives a change in the local client's connection to the host, including an in-process connection on the host.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/host-message-callback">Network::HostMessageCallback</a></td><td>Receives a plugin message from a connected client on the host.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/outgoing-client-command-call-next">Network::OutgoingClientCommandCallNext</a> <span class="d2rl-new">NEW</span></td><td>Runs the next outgoing wrapper layer or the base sender. Each wrapper can do this once per command.</td><td>0.5.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/outgoing-client-command-wrapper">Network::OutgoingClientCommandWrapper</a> <span class="d2rl-new">NEW</span></td><td>Wraps a client command on the sending thread before the next layer can send it to the host.</td><td>0.5.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/server-command-call-next">Network::ServerCommandCallNext</a></td><td>Runs the next server command wrapper layer or the client handler. Each wrapper can do this once per command.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/server-command-observer">Network::ServerCommandObserver</a></td><td>Observes a server command after the client finishes processing and counting it.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/network/server-command-wrapper">Network::ServerCommandWrapper</a></td><td>Wraps a server command before the next client-side layer runs. It can stop the handler but not the dispatcher's prepass.</td><td>0.4.0</td></tr>
</tbody></table>

<h2>Handles</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Network::ChannelHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a channel registered with registerChannel. InvalidChannelHandle identifies no channel.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-type">Network::ClientCommandObserverHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a host-side client command observer. Pass this handle to unobserveClientCommands to remove it. InvalidClientCommandObserverHandle identifies no observer.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-type">Network::ClientCommandWrapperHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a host-side client command wrapper. Pass this handle to unwrapClientCommand to remove it. InvalidClientCommandWrapperHandle identifies no wrapper.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-type">Network::OutgoingClientCommandWrapperHandle</span> = <span class="d2rl-type">uint64_t</span> <span class="d2rl-new">NEW</span></td><td>Identifies a wrapper for an outgoing client command. Pass this handle to unwrapOutgoingClientCommand to remove it. InvalidOutgoingClientCommandWrapperHandle identifies no outgoing wrapper.</td><td>0.5.0</td></tr>
<tr><td><span class="d2rl-type">Network::PeerHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies one connection on a plugin channel. InvalidPeerHandle identifies no connection. Do not reuse a peer handle after its connection closes or the game session ends.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-type">Network::ServerCommandObserverHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a client-side observer of server commands. Pass this handle to unobserveServerCommands to remove it. InvalidServerCommandObserverHandle identifies no observer.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-type">Network::ServerCommandWrapperHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a client-side wrapper of a server command. Pass this handle to unwrapServerCommand to remove it. InvalidServerCommandWrapperHandle identifies no wrapper.</td><td>0.4.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

