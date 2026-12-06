---
title: PluginApi
description: The 15 functions of PluginApi, declared in D2RLPlugin/context.h.
published: true
date: '2026-12-06T22:22:10.807Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:22:10.807Z'
---

<table class="d2rl-functions"><thead><tr><th>Function</th><th>What it does</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/plugin-api/check-expected-bytes">checkExpectedBytes</a></td><td>Compares bytes in the loaded D2R.exe image with the expected bytes. It does not change memory.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/plugin-api/ensure-config">ensureConfig</a></td><td>Creates the plugin config file if it is missing. It leaves an existing file unchanged.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/plugin-api/install-inline-hook">installInlineHook</a></td><td>Installs an inline hook in the loaded D2R.exe image after checking the current bytes.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/plugin-api/log-error">logError</a></td><td>Writes an error entry to the plugin log.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/plugin-api/log-info">logInfo</a></td><td>Writes an informational entry to the plugin log.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/plugin-api/log-warn">logWarn</a></td><td>Writes a warning entry to the plugin log.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/plugin-api/patch-bytes">patchBytes</a></td><td>Replaces bytes in the loaded D2R.exe image after checking their current values.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/plugin-api/patch-fill">patchFill</a></td><td>Fills a range in the loaded D2R.exe image with one byte value after checking the current bytes.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/plugin-api/patch-rel32">patchRel32</a></td><td>Writes a relative jump or call with a signed 32-bit displacement after checking the current bytes.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/plugin-api/patch-write">patchWrite</a></td><td>Writes an integer to the loaded D2R.exe image after checking the current bytes.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/plugin-api/query-service">queryService</a></td><td>Gets a D2RLoader service table by ID and exact ABI version.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/plugin-api/read-config">readConfig</a></td><td>Reads the plugin config file as text. D2RLoader requires two consecutive reads to match.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/plugin-api/register-console-command">registerConsoleCommand</a></td><td>Registers a command for the D2R console. Local commands run in the local console, and a TCP/IP client can send a remote-enabled command to its host.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/plugin-api/write-config">writeConfig</a></td><td>Writes the full plugin config file. It replaces the contents of an existing file.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/plugin-api/write-console-message">writeConsoleMessage</a></td><td>Writes a message to the local D2R console. It does nothing if the console does not exist.</td><td>0.2.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/context">The types of D2RLPlugin/context.h</a></p>

