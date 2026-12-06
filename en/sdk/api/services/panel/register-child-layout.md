---
title: PanelService.registerChildLayout
description: >-
  Registers a plugin layout as a child of the stock player inventory. It does
  not replace the stock layout.
published: true
date: '2026-12-06T23:08:18.251Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:18.251Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> registerChildLayout( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/panels/child-layout-registration">const ChildLayoutRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/panels">ChildLayoutHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>UI thread</span><span>Load only</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/panels.h</span></div>

<p>Call from D2RLoaderLoadPlugin. If the service has already recorded a panel thread, use that thread. Use the same thread for all panel and child layout registrations of this plugin.</p>

<p>For plugin charm-inv and local ID InventoryButton, use data/global/ui/layouts/charm-inv/InventoryButtonhd.json. The file must be strict JSON with a native widget as its root. An active mod can replace the file. With no input flag, D2RLoader loads the child for both keyboard and mouse and controller HD layouts. A controller-only child can use a layout in the controller directory. Legacy non-HD layouts are not supported.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/panels/child-layout-registration">const ChildLayoutRegistration*</a> registration<br>The descriptor. Set structSize to ChildLayoutRegistrationSize, stockPanel to PlayerInventory, and reserved to zero. localId is a null-terminated string of 1 to 64 ASCII letters, digits, hyphens, or underscores.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/panels">ChildLayoutHandle*</a> handle<br>Receives the handle. D2RLoader first sets it to InvalidChildLayoutHandle.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/panels/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>handle contains the staged child layout registration.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>This plugin already uses localId for a panel or child layout.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>stockPanel is not PlayerInventory, reserved is not zero, or flags contains unsupported bits or combines KeyboardMouseOnly with ControllerOnly.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>registration or handle is null, structSize is too small, or localId is invalid.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The plugin is active, its ID is missing, or the call came from the wrong thread.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not obtain access to a loading or active plugin for context.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The plugin has 64 child layout registrations, or an exception prevented registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault, for example while reading the descriptor or writing the handle.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/panel">All functions of PanelService</a></p>

