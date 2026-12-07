---
title: PanelService
description: The 11 functions of PanelService, declared in D2RLPlugin/panels.h.
published: true
date: '2026-12-07T01:37:25.018Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:17.549Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/panels">Types of panels.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> PanelService.<a href="/en/sdk/api/services/panel/bind-player-page-grid">bindPlayerPageGrid</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/panels/player-page-grid-binding">const PlayerPageGridBinding*</a> binding ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Connects an InventoryGridWidget child of a registered panel to a custom player page.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> PanelService.<a href="/en/sdk/api/services/panel/close-panel">closePanel</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/panels">RegistrationHandle</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Closes a registered panel without removing its registration.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> PanelService.<a href="/en/sdk/api/services/panel/get-panel-info">getPanelInfo</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/panels">RegistrationHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/panels/panel-info">PanelInfo*</a> info ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Reads a panel's registration and presentation states. It does not expose a native widget pointer.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> PanelService.<a href="/en/sdk/api/services/panel/open-panel">openPanel</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/panels">RegistrationHandle</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Opens a registered panel. If the panel has a player page binding, D2RLoader applies it when the panel opens.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> PanelService.<a href="/en/sdk/api/services/panel/register-child-layout">registerChildLayout</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/panels/child-layout-registration">const ChildLayoutRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/panels">ChildLayoutHandle*</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Registers a plugin layout as a child of the stock player inventory. It does not replace the stock layout.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> PanelService.<a href="/en/sdk/api/services/panel/register-controller-route">registerControllerRoute</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/panels/controller-route-registration">const ControllerRouteRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/panels">ControllerRouteHandle*</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Registers a panel as a tab of the controller UI switcher.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> PanelService.<a href="/en/sdk/api/services/panel/register-panel">registerPanel</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/panels/panel-registration">const PanelRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/panels">RegistrationHandle*</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Registers a panel by its plugin-local name and writes its handle. This call does not open the panel.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> PanelService.<a href="/en/sdk/api/services/panel/toggle-panel">togglePanel</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/panels">RegistrationHandle</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Closes an open panel or opens a panel that is not open.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> PanelService.<a href="/en/sdk/api/services/panel/unregister-child-layout">unregisterChildLayout</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/panels">ChildLayoutHandle</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Removes a child layout registration from future layout loads. Widgets already loaded stay until D2R reloads the stock panel or restarts.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> PanelService.<a href="/en/sdk/api/services/panel/unregister-controller-route">unregisterControllerRoute</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/panels">ControllerRouteHandle</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Removes a controller route without unregistering its panel. If the route is no longer staged, this call also closes the panel. If the route was selected, this call closes the controller UI switcher.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> PanelService.<a href="/en/sdk/api/services/panel/unregister-panel">unregisterPanel</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/panels">RegistrationHandle</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Closes a panel and removes its registration. Remove any routes for the panel first.</p>
</div>

