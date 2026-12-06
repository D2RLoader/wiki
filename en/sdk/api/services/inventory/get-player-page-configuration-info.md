---
title: InventoryService.getPlayerPageConfigurationInfo
description: Reads a custom page's dimensions, configuration revision, and state.
published: true
date: '2026-12-06T23:08:07.178Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:07.178Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> getPlayerPageConfigurationInfo( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/inventory">PageRegistrationHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/inventory/player-page-configuration-info">PlayerPageConfigurationInfo*</a> info )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<p>The loader sets PlayerPageConfigurationInfoFlagSaveLoadProtected when the configuration state is Configured.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory">PageRegistrationHandle</a> handle<br>The page registration to read.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/player-page-configuration-info">PlayerPageConfigurationInfo*</a> info<br>Non-null output. Set structSize to the buffer size in bytes, at least PlayerPageConfigurationInfoRequiredSize. Width and height are in cells.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>info has the configuration data. Its structSize is the number of bytes written.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The registration or its page slot does not exist.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The registration belongs to a different plugin or load generation.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>handle is InvalidHandle, info is null, or structSize is too small.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The loader could not acquire cleanup access to the plugin.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>An internal exception prevented the read.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>The loader caught a fault, for example while reading or writing info.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/inventory">All functions of InventoryService</a></p>

