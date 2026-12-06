---
title: PanelService
description: The 11 functions of PanelService, declared in D2RLPlugin/panels.h.
published: true
date: '2026-12-06T23:08:17.549Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:17.549Z'
---

<table class="d2rl-functions"><thead><tr><th>Function</th><th>What it does</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/panel/bind-player-page-grid">bindPlayerPageGrid</a></td><td>Connects an InventoryGridWidget child of a registered panel to a custom player page.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/panel/close-panel">closePanel</a></td><td>Closes a registered panel without removing its registration.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/panel/get-panel-info">getPanelInfo</a></td><td>Reads a panel's registration and presentation states. It does not expose a native widget pointer.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/panel/open-panel">openPanel</a></td><td>Opens a registered panel. If the panel has a player page binding, D2RLoader applies it when the panel opens.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/panel/register-child-layout">registerChildLayout</a></td><td>Registers a plugin layout as a child of the stock player inventory. It does not replace the stock layout.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/panel/register-controller-route">registerControllerRoute</a></td><td>Registers a panel as a tab of the controller UI switcher.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/panel/register-panel">registerPanel</a></td><td>Registers a panel by its plugin-local name and writes its handle. This call does not open the panel.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/panel/toggle-panel">togglePanel</a></td><td>Closes an open panel or opens a panel that is not open.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/panel/unregister-child-layout">unregisterChildLayout</a></td><td>Removes a child layout registration from future layout loads. Widgets already loaded stay until D2R reloads the stock panel or restarts.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/panel/unregister-controller-route">unregisterControllerRoute</a></td><td>Removes a controller route without unregistering its panel. If the route is no longer staged, this call also closes the panel. If the route was selected, this call closes the controller UI switcher.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/panel/unregister-panel">unregisterPanel</a></td><td>Closes a panel and removes its registration. Remove any routes for the panel first.</td><td>0.2.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/panels">The types of D2RLPlugin/panels.h</a></p>

