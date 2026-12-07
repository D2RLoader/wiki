---
title: SDK changes
description: What each SDK release added or renamed.
published: true
date: '2026-12-07T00:57:56.793Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:56.793Z'
---

# SDK changes

## SDK 0.5.0 additions

SDK 0.5.0 keeps plugin ABI 5 and the existing service ABI numbers. All additions are new fields at the end of a service or of an event, new constants, or new helper functions. A plugin built with SDK 0.4.0 keeps using the older part of each service.

Network and commands:

- `NetworkService::wrapOutgoingClientCommand` and `unwrapOutgoingClientCommand` let a plugin see or stop a command on the client before the client sends it. See [Outgoing Client Command Wrappers](/en/sdk/guides/network/outgoing-client-command-wrappers).
- Client command events have the player handle of the sender.
- `AdvancedStashItemCommand` is the layout of client command `0x63`, and `WarpXYCommand` is the layout of server command `0x15`.
- `ChatCommandService::postLocalLine` adds a line to the chat of the local player. See [In-game Chat Commands](/en/sdk/guides/chat-commands).

Game rules, items, and events:

- `GameRuleService` has town levels and town rules: `registerTownLevel`, `registerTownRule`, and `unregisterTownRule`.
- `InventoryService::forEachGroundItem` lists the items on the ground, and `ItemService::pickUpGroundItem` picks one up.
- `SharedEventService` has listeners for the label of a ground item and for the edit of an item tooltip: `registerGroundItemLabelListener` and `registerItemTooltipEditListener`.
- Timed state events have the difficulty, the root owner of the source (`sourceRootOwner`), and `existingLevel`.
- A charm page can require an item in the main inventory (`requiredInventoryItemCode`).
- All plugins together can register 8 controller routes. A route has more placements, and a standalone route opens only the plugin panel.

Patches and diagnostics:

- `MutationService::stageRelay` writes a relative call or jump to a target outside the game image.
- `DiagnosticsService::enumerateTrackedModifications` lists the changes that D2RLoader tracks.
- `Diagnostics::CheckExpectedBytesOrCallThrough` accepts a call site that a call-through hook already changed.
- D2RLoader publishes four more of its game functions at the ordinals 2008 to 2011: `GetActFromLevelId`, `PlaceOutdoorPresetGroup`, `GetNamespacedStringIdOrDefault`, and `GetNamespacedStringById`.

Other additions:

- `PluginContext::loaderVersion` and `loaderVersionNumber` give the version of the running D2RLoader. See [D2RLoader version](/en/sdk/versioning#d2rloader-version).
- A dropdown example (`examples/dropdown`).
- A doc comment for each service function, with the side, the thread, the time, and the SDK release of the function.

Check the full service size before you use a new field. For example, `HasNetworkServiceField` tells you if the running D2RLoader has `wrapOutgoingClientCommand`.

## SDK 0.4.0 additions

SDK 0.4.0 raises the plugin ABI to 5. D2RLoader still accepts plugins of ABI 2, 3, and 4.

- Plugin ABI 5 adds the aura callback of an encounter provider and the prime evil threat. See [Boss and Herald modifiers](/en/sdk/guides/encounters).
- `CombatService` reports damage, item effects, procs, reflected damage, skill cost, crushing blows, and timed states. See [Combat Rules](/en/sdk/guides/combat).
- `StatService` has stat rules and can read, set, and refresh a stat of a unit. See [Stat Rules](/en/sdk/guides/stats).
- `ChatCommandService` adds chat commands of a plugin. See [In-game Chat Commands](/en/sdk/guides/chat-commands).
- `NetworkService` has observers and wrappers for client commands and for server commands. The largest plugin message is 4 KiB.
- `LifecycleService` reports a new character. The gameplay event `TownChanged` reports the entry to a town and the exit from it.
- `ItemCreateFlag::StartItem` marks a created item as a character start item.
- `WidgetService` reads and sets the text, the state, and the value of existing widgets, gives the screen rectangle of a widget, and has `releaseHandle`.
- `InputService` has key listeners and the Shift, Control, and Alt keys.
- `ItemService` gives the details and the tooltip text of an item.
- Extended saves allow up to 247 custom player pages. See [Inventory and Custom Player Pages](/en/sdk/guides/inventory).
- `HttpService` has the result `BudgetExhausted`.

## SDK 0.3.0 additions

SDK 0.3.0 adds three features without changing the plugin ABI or the existing service ABI numbers:

- `TableId::TreasureClasses` exposes D2R's compiled runtime form of TreasureClassEx.
- `LifecycleService` can report monster deaths with copied monster and direct killer identities.
- `WidgetService::getInputText` copies the current UTF-8 text from an input box.

These are appended service fields. Check the full service size before using them. A plugin built with SDK 0.2.0 keeps using the older part of each service.

## SDK 0.2.0 source-name changes

Update these names when rebuilding a plugin with SDK 0.2.0:

| Previous name | Current name |
|---|---|
| `D2RL_PLUGIN_API_VERSION` | `D2RL_PLUGIN_ABI_VERSION` |
| `D2RL_PLUGIN_MIN_API_VERSION` | `D2RL_PLUGIN_MIN_ABI_VERSION` |
| `D2RL_PLUGIN_ROLES_API_VERSION` | `D2RL_PLUGIN_ROLES_ABI_VERSION` |
| `D2RL_PLUGIN_HTTP_API_VERSION` | `D2RL_PLUGIN_HTTP_ABI_VERSION` |
| `PluginInfo::apiVersion` and `PluginContext::apiVersion` | `PluginInfo::abiVersion` and `PluginContext::abiVersion` |
| `PluginInfoApiVersionSize` | `PluginInfoAbiVersionSize` |
| `NormalizePluginFlagsForApiVersion` | `NormalizePluginFlagsForAbiVersion` |
| Service types such as `InventoryServiceV1` | `InventoryService` |
| Service version constants such as `InventoryServiceV1Version` | `InventoryService::AbiVersion` |
| Size constants such as `InventoryServiceV1RequiredSize` | `InventoryServiceRequiredSize` |
| Field helpers such as `HasInventoryServiceV1Field` | `HasInventoryServiceField` |

All service types, size constants, and field helpers follow the same naming change. Service queries now take only the typed output pointer: `ctx->QueryService(&inventory)`. The free function is `D2RL::QueryService(ctx, &inventory)`.

Update your C++ files and the `.rc` file that holds the plugin's manifest. The old names have been removed, so these edits are needed before rebuilding. Existing compiled DLLs still use the same data layout, manifest bytes, and entry-point names. The plugin ABI stays at **4**. These source-name changes did not change service ABI numbers. `LocalizationService::AbiVersion` is 2 in SDK 0.2.0 and 0.3.0. Check each service's version in its header.

