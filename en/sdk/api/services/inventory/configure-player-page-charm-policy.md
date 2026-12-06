---
title: InventoryService.configurePlayerPageCharmPolicy
description: >-
  Chooses which carried pages grant charm bonuses. This does not affect which
  items can enter the custom page.
published: true
date: '2026-12-06T23:08:06.045Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:06.045Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> configurePlayerPageCharmPolicy( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/inventory/player-page-charm-policy-configuration">const PlayerPageCharmPolicyConfiguration*</a> configuration )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Load only</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<p>Configure the policy while the page is staged during plugin load. StockInventoryOnly is the default. PlayerPageOnly and StockInventoryAndPlayerPage can require a base item in the main inventory grid. The page stays inactive if activation would cause a carry-one conflict. This does not change page access or remove stored items.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/player-page-charm-policy-configuration">const PlayerPageCharmPolicyConfiguration*</a> configuration<br>Non-null policy. Use PlayerPageCharmPolicyConfigurationSize for structSize to include requiredInventoryItemCode. Form that code with Items::MakeItemCode, or set it to zero for no item requirement. Only the low three bits of flags can specify a PlayerPageInactiveCharmTint. Set reserved to zero.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The loader stored the policy on the staged page.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>Another page that is not closing already has a policy other than StockInventoryOnly.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The page registration is not staged.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>flags has unsupported bits or a tint value that is not valid, or reserved is not zero.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or configuration is null, structSize is too small, page is InvalidHandle, or policy is not valid. This also applies if StockInventoryOnly specifies a nonzero item code.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The registration does not exist.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The registration belongs to a different plugin or load generation.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The loader could not acquire access to the plugin in its current phase.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>An internal exception prevented the policy change.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>The loader caught a fault, for example while reading configuration.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/inventory">All functions of InventoryService</a></p>

