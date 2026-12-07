---
title: PluginInfo
description: >-
  Describes a plugin to D2RLoader. The plugin fills this structure and returns
  its address from D2RLoaderGetPluginInfo.
published: true
date: '2026-12-07T01:37:58.065Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:57.477Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>API v0.2.0</span><span>D2RLPlugin/lifecycle.h</span></div>

<p>D2RLoader reads the structure and its null-terminated strings after that call returns and while loading the plugin. Use static storage for the structure and its strings.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">infoSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. Set it to PluginInfoSize. D2RLoader requires at least PluginInfoRequiredSize.</td></tr>
<tr><td><span class="d2rl-name">abiVersion</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The plugin ABI version. Set it to D2RL_PLUGIN_ABI_VERSION from the SDK you build with. D2RLoader rejects versions outside the range it supports.</td></tr>
<tr><td><span class="d2rl-name">id</span></td><td><span class="d2rl-type">const char*</span></td><td>The unique plugin ID, 1 to 127 bytes. Use lowercase ASCII letters, digits, periods, underscores, and hyphens. Separators cannot be first, last, or adjacent. The ID d2rloader and the prefix d2rloader. are reserved.</td></tr>
<tr><td><span class="d2rl-name">name</span></td><td><span class="d2rl-type">const char*</span></td><td>The display name that D2RLoader records for the plugin. It must not be null or empty.</td></tr>
<tr><td><span class="d2rl-name">version</span></td><td><span class="d2rl-type">const char*</span></td><td>The plugin version. Prefer SemVer 2.0.0. D2RLoader looks for a valid version of at most 63 bytes in the first 256 bytes. If the string is null or empty, or has no version that D2RLoader accepts, D2RLoader records the version as invalid.</td></tr>
<tr><td><span class="d2rl-name">author</span></td><td><span class="d2rl-type">const char*</span></td><td>The author name that D2RLoader records for the plugin. It must not be null or empty.</td></tr>
<tr><td><span class="d2rl-name">description</span></td><td><span class="d2rl-type">const char*</span></td><td>An optional description D2RLoader can show in its detailed log. It may be null or empty.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle/plugin-flags">PluginFlags</a></td><td>The selected plugin role and any optional PluginFlags. D2RLoader rejects unknown flag bits.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t[4]</span></td><td>Reserved for future use. Set all four entries to zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/context/get-plugin-info-fn">GetPluginInfoFn</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/lifecycle">All types of D2RLPlugin/lifecycle.h</a></p>

