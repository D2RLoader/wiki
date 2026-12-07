---
title: NetworkService
description: The 17 functions of NetworkService, declared in D2RLPlugin/network.h.
published: true
date: '2026-12-07T01:37:21.309Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:13.366Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/network">Types of network.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> NetworkService.<a href="/en/sdk/api/services/network/connect-to-host">connectToHost</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Connects a channel to the host of the current game.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> NetworkService.<a href="/en/sdk/api/services/network/get-channel-info">getChannelInfo</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/network/channel-info">ChannelInfo*</a> info ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Reads the channel state, the local client's connection state, and the reason for a rejection.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> NetworkService.<a href="/en/sdk/api/services/network/get-peer-player">getPeerPlayer</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/network">PeerHandle</a> peer, <a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle*</a> player ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Finds the host's player unit for a connected peer and returns a player handle for your plugin.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> NetworkService.<a href="/en/sdk/api/services/network/observe-client-commands">observeClientCommands</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network/client-command-observer-registration">const ClientCommandObserverRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/network">ClientCommandObserverHandle*</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Registers a read-only observer for selected client commands on the host.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> NetworkService.<a href="/en/sdk/api/services/network/observe-server-commands">observeServerCommands</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network/server-command-observer-registration">const ServerCommandObserverRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/network">ServerCommandObserverHandle*</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Registers a read-only observer for selected server commands on the game client.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> NetworkService.<a href="/en/sdk/api/services/network/register-channel">registerChannel</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network/channel-registration">const ChannelRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle*</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Registers a private message channel for local and TCP/IP games. It becomes active after the plugin loads.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> NetworkService.<a href="/en/sdk/api/services/network/send-to-client">sendToClient</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/network">PeerHandle</a> peer, <span class="d2rl-type">uint16_t</span> messageId, <span class="d2rl-type">const void*</span> data, <span class="d2rl-type">uint32_t</span> size ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Sends one plugin message from the host to a connected peer.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> NetworkService.<a href="/en/sdk/api/services/network/send-to-host">sendToHost</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle</a> handle, <span class="d2rl-type">uint16_t</span> messageId, <span class="d2rl-type">const void*</span> data, <span class="d2rl-type">uint32_t</span> size ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Sends one plugin message to the host on a connected channel.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> NetworkService.<a href="/en/sdk/api/services/network/unobserve-client-commands">unobserveClientCommands</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network">ClientCommandObserverHandle</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Removes a client command observer and waits for its callback to finish if it runs on another thread.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> NetworkService.<a href="/en/sdk/api/services/network/unobserve-server-commands">unobserveServerCommands</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network">ServerCommandObserverHandle</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Removes a server command observer and waits for its callback to finish if it runs on another thread.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> NetworkService.<a href="/en/sdk/api/services/network/unregister-channel">unregisterChannel</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network">ChannelHandle</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Removes a channel and closes its connections.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> NetworkService.<a href="/en/sdk/api/services/network/unwrap-client-command">unwrapClientCommand</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network">ClientCommandWrapperHandle</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Removes a client command wrapper and waits for its callback to finish if it runs on another thread.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> NetworkService.<a href="/en/sdk/api/services/network/unwrap-outgoing-client-command">unwrapOutgoingClientCommand</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network">OutgoingClientCommandWrapperHandle</a> handle ) <span class="d2rl-flag">v0.5.0</span> <span class="d2rl-flag d2rl-new">NEW</span></div>
<p>Removes an outgoing client command wrapper and waits for its callback to finish if it runs on another thread.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> NetworkService.<a href="/en/sdk/api/services/network/unwrap-server-command">unwrapServerCommand</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network">ServerCommandWrapperHandle</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Removes a server command wrapper and waits for its callback to finish if it runs on another thread.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> NetworkService.<a href="/en/sdk/api/services/network/wrap-client-command">wrapClientCommand</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network/client-command-wrapper-registration">const ClientCommandWrapperRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/network">ClientCommandWrapperHandle*</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Adds a wrapper to one client command on the host. The wrapper can run the next layer or stop the command.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> NetworkService.<a href="/en/sdk/api/services/network/wrap-outgoing-client-command">wrapOutgoingClientCommand</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network/outgoing-client-command-wrapper-registration">const OutgoingClientCommandWrapperRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/network">OutgoingClientCommandWrapperHandle*</a> handle ) <span class="d2rl-flag">v0.5.0</span> <span class="d2rl-flag d2rl-new">NEW</span></div>
<p>Adds a wrapper to one client command on the client that sends it. The wrapper can send or stop the command.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/network/result">Result</a> NetworkService.<a href="/en/sdk/api/services/network/wrap-server-command">wrapServerCommand</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/network/server-command-wrapper-registration">const ServerCommandWrapperRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/network">ServerCommandWrapperHandle*</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Adds a wrapper to one server command on the game client. The wrapper can run the next layer or stop the handler.</p>
</div>

