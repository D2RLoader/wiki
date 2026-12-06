---
title: PluginFlags
description: >-
  Declares the plugin's role and optional flags. The plugin sets these values in
  PluginInfo.
published: true
date: '2026-12-06T23:08:57.343Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:57.343Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/lifecycle.h</span></div>

<p>For ABI 3 or newer, select one of Client, Server, and Shared. You can also set ModScopedOnly, NativeHooks, or both. D2RLoader treats plugins with ABI 2 as Shared and preserves their other flags.</p>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">None</span></td><td>0</td><td>No flags or role bits. ABI 3 and newer require a role, so None is not valid on its own for those ABIs.</td></tr>
<tr><td><span class="d2rl-type">ModScopedOnly</span></td><td>1</td><td>Restricts the plugin to the active mod's plugin folder. D2RLoader rejects it from the global folder.</td></tr>
<tr><td><span class="d2rl-type">NativeHooks</span></td><td>2</td><td>Declares use of native hooks or native item editing. D2RLoader requires this flag for those operations.</td></tr>
<tr><td><span class="d2rl-type">Client</span></td><td>4</td><td>Selects the client role for UI, input, and other behavior local to a client.</td></tr>
<tr><td><span class="d2rl-type">Server</span></td><td>8</td><td>Selects the server role for behavior on the game host, such as gameplay rules.</td></tr>
<tr><td><span class="d2rl-type">Shared</span></td><td>12</td><td>Selects the role for behavior needed on both sides. D2RLoader includes it in the TCP/IP shared plugin comparison.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/lifecycle/plugin-info">PluginInfo</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/lifecycle">All types of D2RLPlugin/lifecycle.h</a></p>

