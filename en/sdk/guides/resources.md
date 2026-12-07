---
title: Resources and Companion MPQs
description: Plugin files in memory, companion MPQs, plugin strings, and plugin packages.
published: true
date: '2026-12-07T00:57:57.799Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:57.799Z'
---

# Resources and Companion MPQs

Use `ResourceService` to give D2RCore a file from memory. Pass the full virtual path and the file bytes. D2RCore copies both, so the plugin may release its input buffers as soon as the call returns.

Resource paths use forward slashes, begin with `data/`, and include the owning plugin id. For example:

```text
data/global/excel/base/d2rloader/charm-inv/charminv.txt
```

The `d2rloader/<plugin-id>/` part keeps each plugin's files separate. A successful registration returns a handle. Use it to check the resource state or unregister it. D2RCore removes any remaining resources when the plugin unloads.

Resources are chosen in this order, with the first matching path winning:

```text
active mod -> mod-scoped plugin -> global plugin -> D2RLoader -> CASC/base game
```

A mod can replace a plugin default by using the same virtual path in its own MPQ or MPQ folder. It does not need to edit the plugin package. If that copy is invalid, unreadable, or too large, loading fails. D2RCore does not try the next copy.

D2RCore looks beside each plugin DLL for `d2rl-<plugin-id>.mpq`. The DLL should use the matching name `d2rl-<plugin-id>.dll`. During development, the companion may be a folder. Use a packed MPQ for release. A plugin can see only files under its own `d2rloader/<plugin-id>/` path, plus its panel layouts under `data/global/ui/layouts/<plugin-id>/`. A mod-scoped plugin fully replaces a global plugin with the same id, so its companion must contain all of its default files. Put smaller mod overrides in the active mod's own MPQ.

A plugin may replace individual game strings through its own file:

```text
data/local/lng/strings/d2rloader/<plugin-id>/strings.json
```

Each plugin owns a string namespace matching its `PluginInfo.id`, for example `d2rl-sample`. The `d2rl-` prefix is recommended and is not added automatically. A local `Key` defines new text in that namespace. To replace existing text, use its full key, such as `d2r:strCancel` or `d2rloader:D2RLoaderSettingsGeneral`. Supply only the languages you want to change. Custom `id` fields are ignored and can be omitted.

Any mod can override plugin text from its string JSON files by using `<plugin-id>:Key`. It does not need to copy the plugin's file. Mods choose a namespace for their own strings with top-level `"namespace": "sanctuary"` in `d2rloader/metadata.json`. Explicit references and overrides work without this field. Without `namespace`, unqualified mod strings keep native loading and IDs. Excel string references without a namespace always use `d2r:`; custom references need `namespace:Key`. Mod overrides win over plugin overrides. Conflicting plugin overrides are errors. Packed MPQs need a listfile to discover arbitrary string filenames. Native mod filenames already opened by the game also support overrides without a listfile.

Plugin layout text must use explicit references, such as `@charm-inv:CharmInvPanelTitle` or `@d2r:strClose`. This keeps text working when a mod copies the layout. An unqualified plugin layout reference reports an error in the log and notification center, and that layout is not loaded. See [Namespaced strings](https://github.com/D2RLoader/PluginSDK/blob/master/LOCALIZATION.md) for complete examples.

When packaging with `D2RLCompiler build-plugin`, put the plugin id in `data/d2rloader/compiler/table-schemas.json` inside the companion folder. The id must match `PluginInfo.id`. A plugin with strings but no custom tables can use:

```json
{
	"format": 1,
	"plugin": "sp-trading",
	"tables": []
}
```

To package a release, leave the game and run this from the main menu:

```text
d2rl plugin pack <plugin-id-or-file-name>
```

The argument may be the plugin id (`charm-inv`) or its DLL name (`d2rl-charm-inv` or `d2rl-charm-inv.dll`). The active plugin must use a folder as its companion. D2RLoader compiles its custom TXT tables, packs the files, and copies the loaded DLL. It writes the finished pair to `d2rloader/packages/<plugin-id>/` as `d2rl-<plugin-id>.dll` and `d2rl-<plugin-id>.mpq`. It does not change the development folder. Packages keep both TXT and BIN files. The TXT is needed to validate the BIN and is also the file an active mod can replace.

