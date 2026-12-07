---
title: API Reference
description: The functions of the Plugin SDK 0.5.0, by table.
published: true
date: '2026-12-07T01:37:06.383Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:22:05.733Z'
---

<h2>Plugin API</h2>

<p>The functions that each plugin gets with its context.</p>

<ul class="d2rl-services">
<li><a href="/en/sdk/api/plugin-api">PluginApi</a> <span class="d2rl-count">15 functions</span></li>
</ul>

<h2>Services</h2>

<p>The function tables that a plugin gets from <code>queryService</code>.</p>

<ul class="d2rl-services">
<li><a href="/en/sdk/api/services/chat-command">ChatCommandService</a> <span class="d2rl-count">4 functions</span></li>
<li><a href="/en/sdk/api/services/combat">CombatService</a> <span class="d2rl-count">8 functions</span></li>
<li><a href="/en/sdk/api/services/custom-table">CustomTableService</a> <span class="d2rl-count">4 functions</span></li>
<li><a href="/en/sdk/api/services/data-table">DataTableService</a> <span class="d2rl-count">4 functions</span></li>
<li><a href="/en/sdk/api/services/diagnostics">DiagnosticsService</a> <span class="d2rl-count">3 functions</span></li>
<li><a href="/en/sdk/api/services/encounter">EncounterService</a> <span class="d2rl-count">3 functions</span></li>
<li><a href="/en/sdk/api/services/game-rule">GameRuleService</a> <span class="d2rl-count">7 functions</span></li>
<li><a href="/en/sdk/api/services/http">HttpService</a> <span class="d2rl-count">2 functions</span></li>
<li><a href="/en/sdk/api/services/input">InputService</a> <span class="d2rl-count">5 functions</span></li>
<li><a href="/en/sdk/api/services/inventory">InventoryService</a> <span class="d2rl-count">14 functions</span></li>
<li><a href="/en/sdk/api/services/item-interaction">ItemInteractionService</a> <span class="d2rl-count">2 functions</span></li>
<li><a href="/en/sdk/api/services/item">ItemService</a> <span class="d2rl-count">13 functions</span></li>
<li><a href="/en/sdk/api/services/lifecycle">LifecycleService</a> <span class="d2rl-count">8 functions</span></li>
<li><a href="/en/sdk/api/services/localization">LocalizationService</a> <span class="d2rl-count">2 functions</span></li>
<li><a href="/en/sdk/api/services/mutation">MutationService</a> <span class="d2rl-count">8 functions</span></li>
<li><a href="/en/sdk/api/services/network">NetworkService</a> <span class="d2rl-count">17 functions</span></li>
<li><a href="/en/sdk/api/services/overlay">OverlayService</a> <span class="d2rl-count">10 functions</span></li>
<li><a href="/en/sdk/api/services/panel">PanelService</a> <span class="d2rl-count">11 functions</span></li>
<li><a href="/en/sdk/api/services/plugin-communication">PluginCommunicationService</a> <span class="d2rl-count">6 functions</span></li>
<li><a href="/en/sdk/api/services/resource">ResourceService</a> <span class="d2rl-count">3 functions</span></li>
<li><a href="/en/sdk/api/services/shared-event">SharedEventService</a> <span class="d2rl-count">8 functions</span></li>
<li><a href="/en/sdk/api/services/stat">StatService</a> <span class="d2rl-count">5 functions</span></li>
<li><a href="/en/sdk/api/services/thread">ThreadService</a> <span class="d2rl-count">2 functions</span></li>
<li><a href="/en/sdk/api/services/widget">WidgetService</a> <span class="d2rl-count">26 functions</span></li>
</ul>

<h2>Types</h2>

<p>The structs, enums, callback types, and handles that the functions use: <a href="/en/sdk/api/types">types by header</a>.</p>

<h2>D2RCore.dll</h2>

<p>The functions that D2RCore.dll exports by ordinal, for plugins that need more than the services give.</p>

<ul class="d2rl-services">
<li><a href="/en/sdk/api/core-exports">D2RCore exports</a> <span class="d2rl-count">14 functions</span></li>
<li><a href="/en/sdk/api/reimplementations">Reimplemented functions</a> <span class="d2rl-count">12 functions</span></li>
</ul>

<p>Plugin ABI 5: a plugin built with this SDK runs on a D2RLoader that loads plugin ABI 5. D2RLoader loads plugins of ABI 2 to 5.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<p class="d2rl-up">These pages are generated from the SDK headers. To correct a page, change the comment in the header.</p>

