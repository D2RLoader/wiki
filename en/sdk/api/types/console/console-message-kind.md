---
title: ConsoleMessageKind
description: >-
  Selects how the console labels a message. The plugin passes one of these
  values to WriteConsoleMessage.
published: true
date: '2026-12-06T23:08:34.533Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:34.533Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/console.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Output</span></td><td>1</td><td>Labels ordinary output as informational (INF).</td></tr>
<tr><td><span class="d2rl-type">Debug</span></td><td>2</td><td>Labels diagnostic output as debug (DBG).</td></tr>
<tr><td><span class="d2rl-type">Error</span></td><td>3</td><td>Labels a failure as an error (ERR).</td></tr>
<tr><td><span class="d2rl-type">Warning</span></td><td>4</td><td>Labels a warning as WRN.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/plugin-api/write-console-message">PluginApi.writeConsoleMessage</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/console">All types of D2RLPlugin/console.h</a></p>

