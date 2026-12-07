---
title: Services
description: >-
  How to query a service, the ownership rules of service tables, and how to run
  work at the right time. Links to the guide of each service.
published: true
date: '2026-12-07T00:57:56.938Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:56.938Z'
---

# Services

Services are the normal way to use D2RLoader features. Query only the services you need. Check a service table's size before using newer fields.

Some game and UI work must happen at the right time. `ThreadService` can queue a callback, which is a function D2RLoader runs for you. See [Running Work at the Right Time](#running-work-at-the-right-time).

Query a service through the plugin context:

```cpp
const D2RL::InventoryService* inventory = nullptr;
if (ctx->QueryService(&inventory) == D2RL::ServiceQueryResult::Success
	&& D2RL::HasInventoryServiceField(inventory, D2RL::InventoryServiceRequiredSize)) {
	// Use inventory here. D2RLoader still owns it.
}
```

The pointer type selects the service. Each service type defines its `Id` and `AbiVersion`, so the query passes those values automatically. For example, `InventoryService::AbiVersion` identifies the Inventory interface in these headers. Each service has its own independent ABI number.

The query returns `UnsupportedVersion` if the loader knows the service but does not support the requested ABI. A successful query still needs the field checks shown above. The raw overload accepts an explicit ID, ABI number, and `const void**` output for code that needs to request a service without a C++ type.

D2RLoader owns service tables. Do not change or free them. Pass your `PluginContext` to calls that need an owner. You can still query services while the plugin unloads so you can remove registrations, but you cannot add new live state after unloading begins.

## Running Work at the Right Time

D2R needs some work to happen during a UI update or game update. You do not need to create or manage threads. Use `ThreadService::runOnUiThread` or `ThreadService::runOnGameThread` to queue a callback, and D2RLoader runs it at the right time.

Queuing returns right away, and each callback runs once. D2RLoader drops waiting callbacks when the plugin unloads. It also drops waiting game callbacks when the game session changes. Change items and use native item pointers only from a game callback. A remote TCP/IP client must ask the host to make those changes.

## Service guides

- [In-game Chat Commands](/en/sdk/guides/chat-commands): Add commands to the chat input of the game, reply to the typing player, and show local chat lines.
- [Combat Rules](/en/sdk/guides/combat): Change Crushing Blow, timed states, item effects, procs, reflected damage, skill costs, and damage with CombatService listeners.
- [Stat Rules](/en/sdk/guides/stats): Change stat values and stat rules with StatService.
- [Communication Between Plugins](/en/sdk/guides/plugin-communication): Share versioned services and named events between plugins.
- [Display-only Overlays](/en/sdk/guides/overlays): Draw lines, rectangles, and text after the game UI.
- [Lifecycle](/en/sdk/guides/lifecycle): Events for completed table loads and gameplay changes.
- [Resources and Companion MPQs](/en/sdk/guides/resources): Plugin files in memory, companion MPQs, plugin strings, and plugin packages.
- [Custom Tables](/en/sdk/guides/custom-tables): Plugin-owned TXT and BIN tables and their copied rows.
- [Inventory and Custom Player Pages](/en/sdk/guides/inventory): Find existing items, and add custom player pages with their own policies.
- [Item Creation and Transactions](/en/sdk/guides/items): Inspect, create, edit, and delete items, and make all-or-nothing exchanges.
- [Panels, Layouts, and Widgets](/en/sdk/guides/panels): Plugin panels, stock-panel children, custom inventory grids, and controller routes.
- [Local and TCP/IP Messages](/en/sdk/guides/network): Send small private plugin messages in local and TCP/IP games.
- [Client Command Observers](/en/sdk/guides/network/client-command-observers): Observe the commands that a client sends to the server.
- [Client Command Wrappers](/en/sdk/guides/network/client-command-wrappers): Wrap the server handling of client commands.
- [Server Command Observers](/en/sdk/guides/network/server-command-observers): Observe the commands that the server sends to a client.
- [Server Command Wrappers](/en/sdk/guides/network/server-command-wrappers): Wrap the client handling of server commands.
- [Outgoing Client Command Wrappers](/en/sdk/guides/network/outgoing-client-command-wrappers): Wrap the client commands before the client sends them.
- [Input Actions](/en/sdk/guides/input): Named actions and bindings in the Controls menu of D2R.
- [Shared UI Events](/en/sdk/guides/shared-events): Tooltip, ground-label, and panel-message events.
- [Item Interactions](/en/sdk/guides/item-interactions): Activation events for item UI surfaces.
- [Patch Diagnostics](/en/sdk/guides/diagnostics): Find changed executable bytes and the plugin that owns them.
- [Atomic Patch Transactions](/en/sdk/guides/mutations): Apply byte patches, relative calls or jumps, and inline hooks as one checked group.
- [Game Rules](/en/sdk/guides/game-rules): Read the final socket, stack, and skill rules of the current game, and the town rules.
- [HTTP Requests](/en/sdk/guides/http): Send asynchronous HTTPS and loopback HTTP requests.
- [Existing Widgets](/en/sdk/guides/widgets): Find and control existing UI widgets, and use native dropdowns.
- [Localization](/en/sdk/guides/localization): Read the active UTF-8 text of a string id or key.
- [Boss and Herald modifiers](/en/sdk/guides/encounters): Choose the extra modifiers, auras, and tier damage bonus of Herald replacements and bosses.

