---
title: InventoryService.registerPlayerPage
description: >-
  Registers a custom player page and reserves its slot. A page registered during
  plugin load becomes active on commit.
published: true
date: '2026-12-06T23:08:07.619Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:07.619Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> registerPlayerPage( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/inventory/player-page-registration">const PlayerPageRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/inventory">PageRegistrationHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<p>Retail saves allow one custom page and do not record its owner. Extended saves allow up to 247 custom pages and identify each page by plugin ID and logicalId. Keep both IDs stable between releases.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/player-page-registration">const PlayerPageRegistration*</a> registration<br>Non-null page description. Set structSize to PlayerPageRegistrationSize and flags to zero. logicalId is a null-terminated string of 1 to 63 ASCII bytes. Start with a lowercase letter or digit. After the first character, hyphens, underscores, and periods are also allowed.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory">PageRegistrationHandle*</a> handle<br>Non-null output for the page handle. The loader first writes InvalidHandle.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>handle has the new page handle.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>The page identity already exists, or the save format's page limit has been reached.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>flags is not zero.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>registration or handle is null, structSize is too small, or logicalId is invalid. This also applies if the loader cannot copy the plugin ID or the load scope is not Mod or Global.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The loader could not acquire access to the plugin in its current phase.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The loader could not reserve, read, or activate the page, or an internal exception occurred.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>The loader caught a fault, for example while reading registration or writing handle.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/inventory">All functions of InventoryService</a></p>

