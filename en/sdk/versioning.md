---
title: SDK and ABI Versioning
description: >-
  The SDK release, the plugin ABI, the service ABI numbers, field checks, and
  the D2RLoader version.
published: true
date: '2026-12-07T00:57:56.695Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:56.695Z'
---

# SDK and ABI Versioning

These versions describe different parts of a plugin build:

| Version | Source | Used for |
|---|---|---|
| SDK release version, currently `0.5.0` | `D2RL_SDK_VERSION` in `include/D2RLPlugin/version.h` | Identifies the SDK headers and build tools used to build a plugin. |
| Plugin ABI version, currently `5` | `D2RL_PLUGIN_ABI_VERSION` in the same header | Identifies the data layout and function calls shared by a plugin DLL and the loader. |
| Minimum supported plugin ABI, currently `2` | `D2RL_PLUGIN_MIN_ABI_VERSION` in the same header | The oldest plugin ABI the loader accepts. |
| Service ABI version, such as `EncounterService::AbiVersion = 1` | Each service header | Identifies the data layout and function calls for one service, requested through `QueryService`. |
| Plugin release version, such as `1.2.0` | That plugin's `PluginInfo::version` | Plugin release identity, logs, and multiplayer matching. |
| D2RLoader version, such as `1.4.1` | `PluginContext::loaderVersion` and `PluginContext::loaderVersionNumber`, at run time | Identifies the D2RLoader that runs the plugin. |

`D2RL_SDK_VERSION` is a string that plugin code can use to log which SDK it was built with. CMake uses the same value for the project and installed package version. It is not added to DLL metadata or the game's UI automatically.

The plugin manifest and `PluginInfo::abiVersion` declare the plugin ABI. `PluginContext::abiVersion` carries the plugin ABI accepted by the loader. D2RLoader rejects unsupported plugin ABI versions before loading a DLL.

Several SDK releases can use the same plugin ABI while offering different services. Query each service your plugin needs and check its `serviceSize` before reading newer fields. Check that a function pointer is set before calling it. If a required service or field is missing, report the requirement and fail to load cleanly. An optional feature can stay disabled.

For an installed SDK package, `find_package(D2RLPlugin 0.5.0 REQUIRED)` accepts that release or a later one with the same major number. All `0.x` releases share major zero. Use `find_package(D2RLPlugin 0.5.0 EXACT REQUIRED)` to require that specific release. These build-time checks do not check which services the running loader provides.

Plugin ABI 3 introduced roles. D2RLoader treats ABI 2 plugins as `PluginFlags::Shared`. They must match in TCP/IP and are recorded in the character's plugin history.

## D2RLoader version

A plugin can read the version of the D2RLoader that runs it. The plugin context has two fields for it:

- `loaderVersion` is the version text, for example `1.4.1` or `1.4.1-preview.4`. Use it for a log line or a message.
- `loaderVersionNumber` is one number that you can compare. It is `major * 65536 + minor * 256 + patch`, so D2RLoader 1.4.1 gives `0x010401`. `MakeLoaderVersionNumber(1, 4, 1)` builds the same number.

D2RLoader 1.4.1 is the first version that fills these fields. An older D2RLoader gives `0` for the number and a null pointer for the text. Test for these values before you use the fields. `GetLoaderVersionNumber(ctx)` and `GetLoaderVersion(ctx)` read the fields, and they also accept a null context.

```cpp
const uint32_t loader = D2RL::GetLoaderVersionNumber(ctx);
if (loader == 0) {
	ctx->LogInfo("This D2RLoader is older than 1.4.1.");
} else if (loader < D2RL::MakeLoaderVersionNumber(1, 5, 0)) {
	ctx->LogInfo(D2RL::GetLoaderVersion(ctx));
}
```

The version does not tell you which services are present. Query each service and check its size, as described above.

