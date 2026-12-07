---
title: Load a Plugin
description: >-
  Where D2RLoader looks for plugin DLLs, how it finds their imports, the plugin
  roles, and the trust prompt for mod plugins.
published: true
date: '2026-12-07T00:57:56.600Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:56.600Z'
---

# Load a Plugin

Put a global plugin in:

```text
<game>/d2rloader/plugins/
```

Put a mod-scoped plugin in:

```text
<game>/mods/<mod>/d2rloader/plugins/
```

Mod plugins load first. If a mod plugin and global plugin use the same id, the mod copy replaces the global copy while that mod is active.

If your plugin imports other DLLs, put them in the same folder as the plugin DLL. When D2RLoader loads the plugin, Windows looks for these imports in three places only: the plugin's folder, the game folder, and the Windows system folder. It does not look in `PATH` or in the current folder. For example, `d2rl-sample.dll` can import `zstd.dll` from the same `plugins` folder. D2RLoader does not load `zstd.dll` as a plugin, because it has no D2RLoader plugin manifest and does not export `D2RLoaderGetPluginInfo`. The startup log lists it as skipped.

This rule applies to the DLLs in the plugin's import table. If your plugin loads a DLL later, with `LoadLibrary` or with delay loading, Windows does not use this rule. In that case, give the full path of the DLL.

Every plugin using plugin ABI 3 or newer must set exactly one role in `PluginInfo::flags`:

- `PluginFlags::Client` is for UI, input, and other local behavior.
- `PluginFlags::Server` is for gameplay rules and character saves.
- `PluginFlags::Shared` is for behavior needed by both.

The host performs both roles. D2RLoader records server and shared plugins in the character's plugin history. It does not record client-only plugins. In TCP/IP, shared plugins must match between the host and client by id, version, plugin ABI, scope, and compatibility flags. You may combine a role with `ModScopedOnly` and `NativeHooks`.

## Mod plugins and the trust prompt

Before D2RLoader starts a mod that includes plugins or patches, it asks the player once whether to allow them. A mod with 150 plugins gets one prompt, not 150. D2RLoader asks again only when the mod's plugin or patch files change. Then the prompt lists the changed, added, and removed files. Plugins and patches in the global `<game>/d2rloader` folders never cause a prompt.

The prompt covers these files of the active mod:

- every `.dll` file directly in `mods/<mod>/d2rloader/plugins`, including helper DLLs
- every `.json` file directly in `mods/<mod>/d2rloader/patches`

Files in subfolders are not in the list, because D2RLoader does not load them. Companion MPQ files, config files, and other files hold data, so they are not in the list either. Give a helper DLL the `.dll` extension. Then a change to the helper also causes a prompt.

D2RLoader calculates one SHA-256 value, the *extension hash*, from the path, size, and SHA-256 of each listed file. When the player selects **Allow**, D2RLoader saves this hash. When D2RCore starts, it opens every listed file, so that other programs cannot change, rename, or delete them. Then it calculates the hash again. If the hash is different, D2RCore loads none of the mod's plugins and patches, and the player sees a message that the files changed. D2RCore never loads only some of the files, because many mods need their plugins together.

While you develop a mod, a new prompt after each build is not useful. Add your mod folder to `trusted_mods` in `<game>/d2rloader/config/d2rloader.toml`:

```toml
[d2rloader.advanced]
trusted_mods = ["MyDevMod"]
```

D2RLoader does not check the files of a trusted mod. The button "Always allow this mod" in the prompt adds the folder to this list. To turn the prompt off for all mods, set `ask_before_mod_extensions = false`. Debug `-server` and `-client-test` runs never show the prompt.

Limits of the check:

- It covers the files that D2RCore loads when the game starts. If your plugin loads other files later, for example with `LoadLibrary`, the check does not cover them.
- A file that is added to the folder after the check is not loaded as a plugin or a patch. But Windows can still use a new DLL in the `plugins` folder when a plugin imports a DLL with that name.

