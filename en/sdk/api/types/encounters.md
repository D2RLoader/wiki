---
title: Types of encounters.h
description: >-
  The types of D2RLPlugin/encounters.h: 11 structs, 2 enums, 3 callback types, 1
  handle.
published: true
date: '2026-12-06T23:08:39.537Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:39.537Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/encounters/aura">Encounters::Aura</a></td><td>Describes one aura slot. D2RLoader supplies the initial choice and the plugin can supply a different choice.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/encounters/aura-decision">Encounters::AuraDecision</a></td><td>Holds the aura choices after decideAura. D2RLoader fills it with the request's choices before the callback.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/encounters/aura-request">Encounters::AuraRequest</a></td><td>Describes the aura choices for a unique monster with Aura Enchanted. D2RLoader fills it for decideAura.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/encounters/boss-decision">Encounters::BossDecision</a></td><td>Describes the changes for a monster and its clones. The plugin fills it in decideBoss. D2RLoader starts with no clones and no flags set. The decision pointer is valid only during the callback.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/encounters/boss-request">Encounters::BossRequest</a></td><td>Describes a monster for which the provider can request a boss group. D2RLoader fills it for decideBoss.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/encounters/herald-decision">Encounters::HeraldDecision</a></td><td>Describes a replacement Herald. The plugin fills the fields it needs in decideHerald. D2RLoader starts with no flags set and no custom minions. Leave flags zero to decline a replacement. The decision pointer is valid only during the callback.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/encounters/herald-request">Encounters::HeraldRequest</a></td><td>Describes a Herald spawn. D2RLoader fills it for decideHerald. The request pointer is valid only during the callback.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/encounters/modifier-policy">Encounters::ModifierPolicy</a></td><td>Controls extra modifiers, auras, and tier damage. The plugin fills it in a Herald or boss decision. Boss-native skills and existing modifiers stay in place.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/encounters/provider-registration">Encounters::ProviderRegistration</a></td><td>Describes the encounter callbacks and their user data. The plugin fills it before calling registerProvider. D2RLoader copies the callback pointers and userData. It does not keep a pointer to this structure.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/encounters/test-spawn-request">Encounters::TestSpawnRequest</a></td><td>Describes a test encounter to spawn near the player. The plugin fills it before calling runTestSpawn.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/encounters/test-spawn-result">Encounters::TestSpawnResult</a></td><td>Holds the result of a test encounter. The plugin sets structSize before calling runTestSpawn. D2RLoader writes this structure on Success. It can also write it on SpawnFailed when no monster spawns.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Enums</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/encounters/result">Encounters::Result</a></td><td>Reports the outcome of an encounter service call or a provider callback. The service call or callback supplies the value.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/encounters/test-action">Encounters::TestAction</a></td><td>Selects the kind of test encounter. The plugin sets it in TestSpawnRequest.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Callback types</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/encounters/decide-aura-fn">Encounters::DecideAuraFn</a></td><td>Chooses auras when the host applies Aura Enchanted. Use only the request to choose auras for a repeatable result. D2RLoader does not check the calling thread when it selects auras.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/encounters/decide-boss-fn">Encounters::DecideBossFn</a></td><td>Chooses changes for a natural monster spawn in an active Terror Zone with a positive Herald tier. The host also calls it for HeraldBossGroup tests.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/encounters/decide-herald-fn">Encounters::DecideHeraldFn</a></td><td>Chooses whether to replace a Herald when the host processes a queued Herald spawn. The host also calls it for HeraldReplacement tests.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Handles</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Encounters::ProviderHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a provider registration. D2RLoader assigns it in registerProvider. InvalidProviderHandle does not identify a provider.</td><td>0.2.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

