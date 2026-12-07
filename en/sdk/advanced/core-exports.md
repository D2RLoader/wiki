---
title: Low-Level D2RCore Access
description: >-
  The D2RCore exports and the reimplementation exports for plugins that need
  live D2R objects.
published: true
date: '2026-12-07T00:57:59.714Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:59.714Z'
---

# Low-Level D2RCore Access

You can skip this section when starting a plugin. Most plugins should use `PluginContext` and the services above. Direct D2RCore access is for plugins that need live D2R objects or another feature the services do not provide.

D2RCore uses ordinals 1-99 for its named public API. There is no ordinal 0. `D2RLPlugin/core_exports.h` defines the names, ordinals, binary layouts, and function types. `IsInGame` is ordinal 13. `ExecuteConsoleCommand` is ordinal 14. `PrepareHostEnvironment` is ordinal 15.

`ExecuteConsoleCommand` accepts a null-terminated command up to `MaxConsoleCommandLength`. It briefly enables D2R's cheat flag, sends the command, waits for dispatch, and restores the old flag before returning. A `true` result means D2RCore accepted the command, not that the command succeeded. Normal host, operator, and active-mod rules still apply. Call it from the UI, or queue it with `ThreadService::runOnUiThread`.

`PrepareHostEnvironment` is for dedicated-server plugins that create a game without D2RLoader's normal hosting screen. After loading every game resource and Excel table, call it once and then start accepting players. D2RLoader captures the full local fingerprint, plugin inventory, all gameplay banks, item-stat schemas, and handshake data as one immutable server-wide manifest. Repeated calls keep the original frozen manifest.

The dedicated server may host simultaneous Classic, Lord of Destruction, and Reign of the Warlock games. D2RLoader performs a version-neutral transport preflight first, then reads the target game's version from D2R when admitting the player and compares only that game's gameplay bank and item-stat schema.

The error buffer is optional. When supplied, it receives an empty string on success or a null-terminated explanation on failure, truncated to fit. A dedicated server must not accept players when preparation returns `false`.

Keep using `PluginContext` to register commands and write to the console. It tracks ownership and cleans up when the plugin unloads. If you call a public export directly, your plugin must resolve it or link its import library. The SDK header only defines the function.

Ordinal 100 begins D2RCore's private loader API and is not part of the Plugin SDK. Supported low-level game functions use the separate 2000-2999 range.

`DataTableService` gives read-only access to the active compiled Excel tables. It does not expose the loader's main `DataTables` object. Query `ServiceId::DataTable`, choose `Classic`, `Lod`, or `Rotw`, then request a table by its stable `TableId`.

Each `TableView` reports the row pointer, count, size, bank, and load revision. `getRow` reads by physical row index. `findRowById` also supports the logical ids in `Skills` and `Levels`; `Items`, `ItemTypes`, and `TreasureClasses` use their row indexes. `findRowByCode` supports `Items` and `ItemTypes`. Other keyed lookups return `Unsupported`.

`TreasureClasses` is D2R's compiled runtime form of TreasureClassEx. Its rows are not `TreasureClassExTxt` rows. The runtime layout contains a dynamic item list, so always check the reported row size against the layout for the running game build before reading it.

Rows use the compiled layout for the running game build. Set `structSize` on every output and check `rowSize` before casting a pointer. Use this service only from a game callback. Row pointers are read-only and expire when the next table load starts. Do not store, change, or free them. The service is unavailable during a load. `DataTablesLoadedEvent` tells the plugin when the new rows are ready.

`D2RLPlugin/reimplementation_exports.h` lists the public low-level game functions at ordinals 2000-2999, along with their stability and function types. The first supported functions are:

* `GetLevelIdFromUnit` at ordinal 2000
* `GetLevelIdFromRoomContext` at ordinal 2001
* `GetItemHandednessForUnit` at ordinal 2002
* `CanEquipItemPair` at ordinal 2003
* `GenerateUnitCastId` at ordinal 2004
* `SetUnitCastId` at ordinal 2005
* `TryGetMonumodConstant` at ordinal 2006
* `CastAmplifyDamage` at ordinal 2007
* `GetActFromLevelId` at ordinal 2008
* `PlaceOutdoorPresetGroup` at ordinal 2009 (target-specific)
* `GetNamespacedStringIdOrDefault` at ordinal 2010
* `GetNamespacedStringById` at ordinal 2011

The level helpers return zero for a null pointer or an object with no current level. `GetItemHandednessForUnit` returns a named handedness value. It treats a null or non-item pointer as one-handed. `CanEquipItemPair` accepts a missing item because one item cannot cause a pair conflict. Its optional flag enables the standard 3.2 CharStats off-hand rule.

`GenerateUnitCastId` returns `UINT32_MAX` for a null game. Otherwise it advances the game's cast-group counter and wraps `0x7FFFFFFE` to `1`. `SetUnitCastId` does nothing for a null unit. Custom missile and skill handlers can use these helpers for D2R's normal next-hit-delay grouping.

`TryGetMonumodConstant` copies one signed `monumod.constants` value for a game version. It returns false if the version, table, row, or output is invalid. `CastAmplifyDamage` applies the retail 3.2 Cursed modifier. Rows 34 and 35 choose the normal and alternate chance. Monster flags decide whether it can run, then D2R's normal radius function applies the curse. Its game and unit arguments must be matching live objects. Passing null does nothing.

`GetActFromLevelId` takes a game version (`GameVersionClassic`, `GameVersionLod`, or `GameVersionRotw`) and a level ID. It returns the zero-based act from the `Act` column of the `Levels` table, so act I is 0. It returns 0 for an invalid level ID or act. It reads the data tables. Call it on the game thread while the tables are loaded, for example from a game callback.

`PlaceOutdoorPresetGroup` tries to place one outdoor preset at a random free position of a level that the game is building. Its arguments are the game version, the DRLG level, the `LvlPrest` row, the variant, and the native offset and flags values for the fit check. It returns 1 when it placed the preset and 0 when no position fits. Call it only on the thread that builds this level, while the level's outdoor grids exist. A null level or layout stops the process. This function is target-specific: its arguments follow the current game build.

`GetNamespacedStringIdOrDefault` returns the string number of a key, such as `d2r:Key` or `my_mod:Key`. A key without a namespace uses `d2r`. If the key is empty, its `data` is null, or no string table defines it, the function returns your `missing` value. Pass the key as a `StringView`: `data` points to the characters and `size` is the length in bytes, without a terminating NUL. `GetNamespacedStringById` returns the text of a string number, or the game's missing-string text. Call both functions on the game thread after the string tables are loaded. Copy the returned text if you need it later. It stays valid only until the next string table reload.

In this example, `getStringIdOrDefault` (type `GetNamespacedStringIdOrDefaultFn`) and `getStringById` (type `GetNamespacedStringByIdFn`) are the functions at ordinals 2010 and 2011 of `D2RCore.dll`:

```cpp
using namespace D2RL::Reimplementations;
const StringView key { "my_mod:Greeting", 15 };
const uint16_t   id   = getStringIdOrDefault(&key, 0);
const char*      text = getStringById(id);
```

Every other non-null argument must point to the right live D2R object. Call these functions only from a game callback where that object is valid. They cannot make an old or guessed address safe.

The `data-tables` sample shows the safer service-based path. It registers a custom TXT file and its compiled layout, logs the custom rows after each load, reads the RotW `Levels` table, and finds level 124.

