---
title: PanelService.registerPanel
description: >-
  Registers a panel by its plugin-local name and writes its handle. This call
  does not open the panel.
published: true
date: '2026-12-06T23:08:18.528Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:18.528Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> registerPanel( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/panels/panel-registration">const PanelRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/panels">RegistrationHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>UI thread</span><span>Load only</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/panels.h</span></div>

<p>Call from D2RLoaderLoadPlugin. If the service has already recorded a panel thread, use that thread. Use the same thread for all panel and child layout registrations of this plugin.</p>

<p>D2RLoader copies localId and joins the plugin ID and localId with a slash to form the logical name. For plugin charm-inv and local ID CharmInvPanel, use data/global/ui/layouts/charm-inv/CharmInvPanelhd.json. The root must be a Panel or a derived panel type. Its name must match the logical name exactly. CloseOnEscape lets Escape close the panel. GameplayLeftSlot puts the panel beside player inventory and closes incompatible panels. If D2RLoader opened the inventory, it closes it with the panel. TextEntry suppresses plugin actions and D2R hotkeys while an input text box in the panel has focus.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/panels/panel-registration">const PanelRegistration*</a> registration<br>The descriptor. Set structSize to PanelRegistrationSize. localId is a null-terminated string of 1 to 64 ASCII letters, digits, hyphens, or underscores.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/panels">RegistrationHandle*</a> handle<br>Receives the handle. D2RLoader first sets it to InvalidHandle.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>handle contains the staged panel registration.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>This plugin already uses localId for a panel or child layout.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>flags contains unsupported bits.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>registration or handle is null, structSize is too small, or localId is invalid.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The plugin is active, its ID is missing, or the call came from the wrong thread.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not obtain access to a loading or active plugin for context.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The plugin has 64 panel registrations, or an exception prevented registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault, for example while reading the descriptor or writing the handle.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/panel">All functions of PanelService</a></p>

