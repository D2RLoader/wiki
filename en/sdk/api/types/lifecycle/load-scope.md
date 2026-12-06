---
title: LoadScope
description: >-
  Identifies the plugin folder that D2RLoader used. D2RLoader sets the load
  scope in PluginContext.
published: true
date: '2026-12-06T23:08:57.179Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:57.179Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/lifecycle.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Mod</span></td><td>1</td><td>The plugin comes from the active mod's D2RLoader plugin folder.</td></tr>
<tr><td><span class="d2rl-type">Global</span></td><td>2</td><td>The plugin comes from the game's global D2RLoader plugin folder, outside the active mod.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/context/plugin-context">PluginContext</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/lifecycle">All types of D2RLPlugin/lifecycle.h</a></p>

