---
title: Plugin SDK
description: Guides and reference pages for plugin developers.
published: true
date: '2026-12-07T01:07:14.734Z'
tags: []
editor: markdown
dateCreated: '2026-10-13T05:03:34.134Z'
---

# Plugin SDK

The public SDK exposes services, callbacks, structures, and enums to plugins.
Use the public SDK contracts rather than game addresses or private loader details.

The SDK source, the headers, and the examples are in the [PluginSDK repository](https://github.com/D2RLoader/PluginSDK).

## Start here

- [Getting started](/en/sdk/getting-started): the header map, the CMake setup, the embedded config, the required exports, and the build of the examples.
- [Load a Plugin](/en/sdk/loading-plugins): the plugin folders, the imports of a plugin, the plugin roles, and the trust prompt for mod plugins.
- [SDK and ABI Versioning](/en/sdk/versioning): the SDK release, the plugin ABI, the service ABI numbers, and the field checks.
- [SDK changes](/en/sdk/changes): what each SDK release added or renamed.

## Guides and reference

- [Services](/en/sdk/guides): how to query a service, how to run work at the right time, and one guide for each service.
- [API Reference](/en/sdk/api): each function, struct, enum, and callback type, generated from the comments in the headers.
- [Low-Level D2RCore Access](/en/sdk/advanced/core-exports): the D2RCore exports, for plugins that need live D2R objects.

SDK guides and examples can receive community edits. See [Contributing](/en/contributing).
Maintainers control the API reference pages. To correct one, change the comment in the header.

