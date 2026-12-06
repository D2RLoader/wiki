---
title: GameRuleService.getMaxSockets
description: Reads the maximum number of sockets for an item under the current game rules.
published: true
date: '2026-12-06T23:08:03.548Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:03.548Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/game-rules/result">Result</a> getMaxSockets( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a> item, <span class="d2rl-type">uint32_t*</span> maximum )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>UI or game thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/game_rules.h</span></div>

<p>The limit includes the rules for Larzuk and applicable Horadric Cube recipes.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a> item<br>The item handle owned by this plugin.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">uint32_t*</span> maximum<br>Receives the socket count. It must point to writable memory.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/game-rules/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>maximum has the socket count. It is zero if the item data needed for the calculation is missing.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or maximum is null, or item is InvalidItemHandle.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>item belongs to another plugin, is no longer valid, or does not identify an item on this side.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call did not come from the UI thread or from the game thread with a current game.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get access to the plugin. It must be loading or active.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not read the item handle table.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader could not write to maximum or caught a fault during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/game-rule">All functions of GameRuleService</a></p>

