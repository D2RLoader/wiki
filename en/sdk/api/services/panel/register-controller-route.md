---
title: PanelService.registerControllerRoute
description: Registers a panel as a tab of the controller UI switcher.
published: true
date: '2026-12-06T23:08:18.389Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:18.389Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> registerControllerRoute( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/panels/controller-route-registration">const ControllerRouteRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/panels">ControllerRouteHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>UI thread</span><span>Load only</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/panels.h</span></div>

<p>Call while the plugin loads, on the thread that registered the staged panel. If the service has already recorded a panel thread, use that thread. Routes with the same placement keep their registration order. If a mod's layout has no stock tab at that placement, the route has no tab. PairWithPlayerInventory opens the panel on the left and stock inventory on the right. With flags set to None, D2RLoader opens and focuses only the plugin panel. That panel cannot use GameplayLeftSlot.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/panels/controller-route-registration">const ControllerRouteRegistration*</a> registration<br>The descriptor. Set structSize to ControllerRouteRegistrationSize and reserved to zero. D2RLoader copies localizedLabelKey. Use a null-terminated key with an initial at sign and at least one character after it. The key can contain at most 255 ASCII characters, including the at sign, with no spaces or controls.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/panels">ControllerRouteHandle*</a> handle<br>Receives the route handle. D2RLoader first sets it to InvalidControllerRouteHandle.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>handle contains the staged route registration.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No panel registration has the specified panel handle.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The panel belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The placement or flag bits are unsupported, or reserved is not zero.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>registration or handle is null, structSize is too small, the panel handle is invalid, the label key is invalid, or a standalone route uses a GameplayLeftSlot panel.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The plugin is active, the panel is not staged, or the call came from the wrong thread.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not obtain access to a loading or active plugin for context.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>All plugins together have 8 route registrations, or an exception prevented registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault, for example while reading the descriptor or writing the handle.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/panel">All functions of PanelService</a></p>

