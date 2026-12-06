---
title: Types of panels.h
description: 'The types of D2RLPlugin/panels.h: 5 structs, 8 enums, 3 handles.'
published: true
date: '2026-12-06T23:09:09.854Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:09.854Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/panels/child-layout-registration">Panels::ChildLayoutRegistration</a></td><td>Describes a widget layout that the plugin registers during load. D2RLoader adds it as a child of the selected stock panel.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/panels/controller-route-registration">Panels::ControllerRouteRegistration</a></td><td>Describes a controller UI switcher tab that the plugin registers during load.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/panels/panel-info">Panels::PanelInfo</a></td><td>Holds information about a panel registration. The plugin supplies the size and D2RLoader fills the structure. The panel and its handle remain owned by D2RLoader.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/panels/panel-registration">Panels::PanelRegistration</a></td><td>Describes a panel that the plugin registers from D2RLoaderLoadPlugin.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/panels/player-page-grid-binding">Panels::PlayerPageGridBinding</a></td><td>Describes a binding from an InventoryGridWidget child to a registered player page. The plugin fills this structure during load, while both registrations are staged.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Enums</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/panels/child-layout-flags">Panels::ChildLayoutFlags</a></td><td>Selects the input layouts that can include a child layout. The plugin sets these bits in ChildLayoutRegistration. Do not combine KeyboardMouseOnly and ControllerOnly.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/panels/controller-route-flags">Panels::ControllerRouteFlags</a></td><td>Selects how a controller route presents its panel. The plugin sets these bits in ControllerRouteRegistration.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/panels/controller-route-placement">Panels::ControllerRoutePlacement</a></td><td>Selects the stock controller tab that a route tab follows. The plugin supplies this value in ControllerRouteRegistration. Routes do not change the stock tab order. Pause stays the last stock tab in the stock layout.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/panels/panel-flags">Panels::PanelFlags</a></td><td>Selects optional panel behavior. The plugin sets these bits in PanelRegistration.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/panels/presentation-state">Panels::PresentationState</a></td><td>Describes whether a panel is open. D2RLoader derives this state from the native widget and reports it in PanelInfo.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/panels/registration-state">Panels::RegistrationState</a></td><td>Describes the lifetime of a registration. D2RLoader reports the panel's state in PanelInfo.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/panels/result">Panels::Result</a></td><td>Reports the outcome of a PanelService call. D2RLoader returns one of these values.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/panels/stock-panel">Panels::StockPanel</a></td><td>Selects the stock panel that receives a child layout. The plugin supplies this value in ChildLayoutRegistration.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Handles</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Panels::ChildLayoutHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a registered child layout. The plugin receives it from registerChildLayout and uses it to unregister the layout. InvalidChildLayoutHandle (zero) identifies no child layout registration.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-type">Panels::ControllerRouteHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a registered controller route. The plugin receives it from registerControllerRoute and uses it to unregister the route. InvalidControllerRouteHandle (zero) identifies no controller route registration.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-type">Panels::RegistrationHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a panel registration that D2RLoader owns. The plugin receives it from registerPanel. InvalidHandle (zero) identifies no panel registration.</td><td>0.2.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

