---
title: EncounterService
description: The 3 functions of EncounterService, declared in D2RLPlugin/encounters.h.
published: true
date: '2026-12-06T23:08:02.504Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:02.504Z'
---

<table class="d2rl-functions"><thead><tr><th>Function</th><th>What it does</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/encounter/register-provider">registerProvider</a></td><td>Registers callbacks that decide how the game host handles Heralds, boss groups, and auras. Only one provider can be registered at a time, even for the same plugin.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/encounter/run-test-spawn">runTestSpawn</a></td><td>Spawns a test encounter near the player in a Terror Zone with an active Herald tier.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/encounter/unregister-provider">unregisterProvider</a></td><td>Removes the encounter provider that the plugin registered.</td><td>0.4.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/encounters">The types of D2RLPlugin/encounters.h</a></p>

