---
title: EncounterService
description: The 3 functions of EncounterService, declared in D2RLPlugin/encounters.h.
published: true
date: '2026-12-07T01:37:12.414Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:02.504Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/encounters">Types of encounters.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/encounters/result">Result</a> EncounterService.<a href="/en/sdk/api/services/encounter/register-provider">registerProvider</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/encounters/provider-registration">const ProviderRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/encounters">ProviderHandle*</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Registers callbacks that decide how the game host handles Heralds, boss groups, and auras. Only one provider can be registered at a time, even for the same plugin.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/encounters/result">Result</a> EncounterService.<a href="/en/sdk/api/services/encounter/run-test-spawn">runTestSpawn</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">D2R::Game::Client*</span> client, <a class="d2rl-type" href="/en/sdk/api/types/encounters/test-spawn-request">const TestSpawnRequest*</a> request, <a class="d2rl-type" href="/en/sdk/api/types/encounters/test-spawn-result">TestSpawnResult*</a> result ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Spawns a test encounter near the player in a Terror Zone with an active Herald tier.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/encounters/result">Result</a> EncounterService.<a href="/en/sdk/api/services/encounter/unregister-provider">unregisterProvider</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/encounters">ProviderHandle</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Removes the encounter provider that the plugin registered.</p>
</div>

