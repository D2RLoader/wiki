---
title: EncounterService.registerProvider
description: >-
  Registers callbacks that decide how the game host handles Heralds, boss
  groups, and auras. Only one provider can be registered at a time, even for the
  same plugin.
published: true
date: '2026-12-06T23:08:02.663Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:02.663Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/encounters/result">Result</a> registerProvider( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/encounters/provider-registration">const ProviderRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/encounters">ProviderHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Any thread</span><span>Load only</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/encounters.h</span></div>

<p>Register while your plugin loads so D2RLoader can activate the callbacks when loading ends. A call from an already active plugin can register a provider, but its callbacks stay inactive.</p>

<p>The host calls decideHerald when it creates a Herald. The callback chooses whether to replace the Herald and can set the replacement's minions, loot source, health, and extra modifiers. The host calls decideBoss when it processes a natural monster spawn in a Terror Zone with an active Herald tier. The callback chooses clones and can apply Herald tier bonuses and extra modifiers to the group. Both callbacks can mark the monsters they affect as prime evils for the D2RLoader threat rule. The host also calls these callbacks on the game thread for the matching test spawns. The host calls decideAura when it assigns auras to a unique monster with Aura Enchanted. The callback can keep or change the aura choices from the game or the modifier policy. Use only the request to make the choice because the host can ask again for the same monster.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/encounters/provider-registration">const ProviderRegistration*</a> registration<br>The callbacks and their user data. Set structSize to ProviderRegistrationSize. decideHerald and decideBoss are required. decideAura can be null and needs plugin ABI 5 or newer.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/encounters">ProviderHandle*</a> handle<br>Receives the provider handle. It must be writable.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/encounters/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader registered the provider and wrote its handle.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>A provider is already registered.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context, registration, handle, decideHerald, or decideBoss is null, or registration-&gt;structSize is smaller than ProviderRegistrationSize.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not obtain access to a plugin that is loading or active.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not store the registration, for example if allocation failed.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call, for example when writing the handle.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/encounter">All functions of EncounterService</a></p>

