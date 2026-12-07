---
title: PluginApi
description: The 15 functions of PluginApi, declared in D2RLPlugin/context.h.
published: true
date: '2026-12-07T00:58:59.480Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:22:10.807Z'
---

<p>The structs, enums, and handles of this table are on <a href="/en/sdk/api/types/context">Types of context.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><span class="d2rl-type">bool</span> PluginApi.<a href="/en/sdk/api/plugin-api/check-expected-bytes">checkExpectedBytes</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <span class="d2rl-type">uint64_t</span> rva, <span class="d2rl-type">const void*</span> expected, <span class="d2rl-type">uint32_t</span> expectedSize ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Compares bytes in the loaded D2R.exe image with the expected bytes. It does not change memory.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><span class="d2rl-type">bool</span> PluginApi.<a href="/en/sdk/api/plugin-api/ensure-config">ensureConfig</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <span class="d2rl-type">const char*</span> defaultToml ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Creates the plugin config file if it is missing. It leaves an existing file unchanged.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><span class="d2rl-type">bool</span> PluginApi.<a href="/en/sdk/api/plugin-api/install-inline-hook">installInlineHook</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <a class="d2rl-type" href="/en/sdk/api/types/hooks/inline-hook-registration">const InlineHookRegistration*</a> hook ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Installs an inline hook in the loaded D2R.exe image after checking the current bytes.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><span class="d2rl-type">void</span> PluginApi.<a href="/en/sdk/api/plugin-api/log-error">logError</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <span class="d2rl-type">const char*</span> message ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Writes an error entry to the plugin log.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><span class="d2rl-type">void</span> PluginApi.<a href="/en/sdk/api/plugin-api/log-info">logInfo</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <span class="d2rl-type">const char*</span> message ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Writes an informational entry to the plugin log.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><span class="d2rl-type">void</span> PluginApi.<a href="/en/sdk/api/plugin-api/log-warn">logWarn</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <span class="d2rl-type">const char*</span> message ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Writes a warning entry to the plugin log.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><span class="d2rl-type">bool</span> PluginApi.<a href="/en/sdk/api/plugin-api/patch-bytes">patchBytes</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <span class="d2rl-type">uint64_t</span> rva, <span class="d2rl-type">const void*</span> expected, <span class="d2rl-type">uint32_t</span> expectedSize, <span class="d2rl-type">const void*</span> bytes, <span class="d2rl-type">uint32_t</span> size ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Replaces bytes in the loaded D2R.exe image after checking their current values.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><span class="d2rl-type">bool</span> PluginApi.<a href="/en/sdk/api/plugin-api/patch-fill">patchFill</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <span class="d2rl-type">uint64_t</span> rva, <span class="d2rl-type">const void*</span> expected, <span class="d2rl-type">uint32_t</span> expectedSize, <span class="d2rl-type">uint8_t</span> value, <span class="d2rl-type">uint32_t</span> size ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Fills a range in the loaded D2R.exe image with one byte value after checking the current bytes.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><span class="d2rl-type">bool</span> PluginApi.<a href="/en/sdk/api/plugin-api/patch-rel32">patchRel32</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <span class="d2rl-type">uint64_t</span> rva, <span class="d2rl-type">const void*</span> expected, <span class="d2rl-type">uint32_t</span> expectedSize, <span class="d2rl-type">uint64_t</span> targetRva, <span class="d2rl-type">uint32_t</span> size, <a class="d2rl-type" href="/en/sdk/api/types/patching/rel32-patch-kind">Rel32PatchKind</a> kind ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Writes a relative jump or call with a signed 32-bit displacement after checking the current bytes.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><span class="d2rl-type">bool</span> PluginApi.<a href="/en/sdk/api/plugin-api/patch-write">patchWrite</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <span class="d2rl-type">uint64_t</span> rva, <span class="d2rl-type">const void*</span> expected, <span class="d2rl-type">uint32_t</span> expectedSize, <span class="d2rl-type">uint64_t</span> value, <span class="d2rl-type">uint32_t</span> size ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Writes an integer to the loaded D2R.exe image after checking the current bytes.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/services/service-query-result">ServiceQueryResult</a> PluginApi.<a href="/en/sdk/api/plugin-api/query-service">queryService</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/services/service-id">ServiceId</a> serviceId, <span class="d2rl-type">uint32_t</span> serviceVersion, <span class="d2rl-type">const void**</span> service ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Gets a D2RLoader service table by ID and exact ABI version.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><span class="d2rl-type">bool</span> PluginApi.<a href="/en/sdk/api/plugin-api/read-config">readConfig</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <span class="d2rl-type">char*</span> output, <span class="d2rl-type">uint32_t</span> outputSize, <span class="d2rl-type">uint32_t*</span> requiredSize ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Reads the plugin config file as text. D2RLoader requires two consecutive reads to match.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><span class="d2rl-type">bool</span> PluginApi.<a href="/en/sdk/api/plugin-api/register-console-command">registerConsoleCommand</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <a class="d2rl-type" href="/en/sdk/api/types/console/console-command-registration">const ConsoleCommandRegistration*</a> command ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Registers a command for the D2R console. Local commands run in the local console, and a TCP/IP client can send a remote-enabled command to its host.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><span class="d2rl-type">bool</span> PluginApi.<a href="/en/sdk/api/plugin-api/write-config">writeConfig</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <span class="d2rl-type">const char*</span> tomlText ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Writes the full plugin config file. It replaces the contents of an existing file.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><span class="d2rl-type">void</span> PluginApi.<a href="/en/sdk/api/plugin-api/write-console-message">writeConsoleMessage</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <span class="d2rl-type">const char*</span> message, <a class="d2rl-type" href="/en/sdk/api/types/console/console-message-kind">ConsoleMessageKind</a> kind ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Writes a message to the local D2R console. It does nothing if the console does not exist.</p>
</div>

