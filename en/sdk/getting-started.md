---
title: Getting started
description: >-
  Set up a plugin project with the SDK, embed the default config, export the
  entry points, and build the examples.
published: true
date: '2026-12-07T00:57:56.487Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:56.487Z'
---

# Getting started

## Requirements

* Windows x64
* CMake 3.29+
* MSVC or clang-cl
* D2RLoader with plugin ABI 5 support and the services your plugin requires

## Start a Plugin

Add the SDK to your build, then include:

```cpp
#include <D2RLPlugin/api.h>
```

`api.h` is the normal starting point. If you want narrow includes, use this as the map:

| Header | Use it for |
|---|---|
| `services.h` | Stable service ids and service-query results. |
| `handles.h` | Safe `PlayerHandle` and `ItemHandle` values used by inventory, item, and network services. |
| `lifecycle_events.h` | Events for completed table loads and gameplay changes. |
| `resources.h` | Files stored in memory under the plugin's resource path. Singular `resource.h` only contains Windows resource ids. |
| `custom_tables.h` | Plugin-owned TXT/BIN table layouts and copied rows. |
| `data_tables.h` | Read-only access to D2R's compiled tables. |
| `inventory.h` | Existing-item discovery plus custom player pages and their policies. |
| `item.h` | Item inspection, creation, editing, deletion, and all-or-nothing exchanges. |
| `item_interactions.h` | Semantic activation events for proven item UI surfaces. |
| `panels.h` | Plugin panels, stock-panel children, custom inventory grids, and controller routes. |
| `widgets.h` | Safe lookup and basic control of existing UI widgets. |
| `input.h` | Named actions and bindings in D2R's Controls menu. |
| `network.h` | Private plugin messages for local and TCP/IP games, and observers and wrappers of client commands and server commands. |
| `client_commands.h` | Opcode masks and the checked layouts of client commands. |
| `server_commands.h` | The checked layouts of server commands, and the opcode set of all game commands. |
| `shared_events.h` | Shared tooltip and UI-message listeners. |
| `diagnostics.h` | Detection and ownership reporting for changed executable bytes. |
| `game_rules.h` | Final socket, stack, and skill-allocation rules. |
| `http.h` | Asynchronous HTTPS and loopback HTTP requests with copied inputs and bounded responses. |
| `threads.h` | Queue one task for the UI or the game. |
| `localization.h` | Copied active UTF-8 text by id or key. |
| `overlay.h` | Display-only lines, rectangles, and text drawn after the game UI. |
| `plugin_communication.h` | Versioned services and named events shared between plugins. |
| `core_exports.h` | Advanced D2RCore functions at ordinals 1-99. |
| `reimplementation_exports.h` | Advanced game functions using raw objects at ordinals 2000-2999. |

The two export headers are low-level contracts. A normal service-based plugin does not need them.

Link your plugin to the SDK target:

```cmake
add_subdirectory(path/to/D2RLoader-PluginSDK)

add_library(MyPlugin SHARED my_plugin.cpp my_plugin.rc)
target_link_libraries(MyPlugin PRIVATE D2RLPlugin::D2RLPlugin)
```

If the SDK is installed, use the package instead:

```cmake
find_package(D2RLPlugin CONFIG REQUIRED)

add_library(MyPlugin SHARED my_plugin.cpp my_plugin.rc)
target_link_libraries(MyPlugin PRIVATE D2RLPlugin::D2RLPlugin)
```

Keep the default settings in one TOML file and embed it in the DLL:

```cmake
d2rlplugin_embed_config(
	TARGET MyPlugin
	FILE "${CMAKE_CURRENT_SOURCE_DIR}/my-plugin.toml"
)
```

D2RLoader creates `<scope>/d2rloader/config/<plugin-id>.toml` before loading the plugin, but only when the file is missing. It never replaces an existing user or mod config. The file passed to `d2rlplugin_embed_config` is the only default copy you need to maintain. You may also ship a loose copy, but the DLL copy is used when that file is missing. The embedded file must contain something and must be no larger than 1 MiB.

Shared plugins can declare which config values affect multiplayer gameplay in the embedded default file:

```toml
[my-plugin]
enabled = true
monster_scale = 1.25
theme = "dark"

[d2rl]
match = ["my-plugin.enabled", "my-plugin.monster_scale"]
```

D2RLoader compares the effective values at those exact paths. TOML formatting, comments, key order, and unlisted values do not matter. The embedded list is authoritative; an edited user config cannot change which values are compared. List only settings that affect shared gameplay. Do not list secrets or client-only display settings.

Each path must exist in the embedded defaults and use the same casing. A plugin can list up to 64 unique paths. Plugins that parse the whole config file with a strict schema must allow the reserved `d2rl` table. Plugins without `d2rl.match` keep their existing binary-only compatibility check.

At minimum, a DLL plugin must:

* embed the D2RLoader plugin manifest resource
* export `D2RLoaderGetPluginInfo`
* export `D2RLoaderLoadPlugin`

Export `D2RLoaderUnloadPlugin` when the plugin has cleanup to do.

`PluginInfo::version` should contain a Semantic Versioning 2.0.0 value no longer than 63 characters. Examples include `1.2.0`, `1.5.8-altfix.1`, and `1.2.0+rotw`. D2RLoader extracts the first valid version for public compatibility details. If none is found, it uses `invalid` without preventing the plugin from loading.

## Build the Examples

Build every example from the SDK root:

```powershell
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
```

Or build only the example you need:

```powershell
cmake --build build --target D2RLHelloConsolePlugin
```

To run the SDK checks too:

```powershell
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTING=ON
cmake --build build --target D2RLPluginTests
ctest --test-dir build --output-on-failure
```

With the MSVC developer environment open and clang-cl on `PATH`, the Debug workflow runs all three steps:

```powershell
cmake --workflow --preset debug
```

Tests are enabled in the Debug preset and disabled in Release. `ctest --preset debug` runs the tests that have already been built. Use `cmake --build --preset debug-tests` to build the checks first.

The build copies sample plugins under the output `d2rloader` folder.

