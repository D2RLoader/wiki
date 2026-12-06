---
title: Encounters::Result
description: >-
  Reports the outcome of an encounter service call or a provider callback. The
  service call or callback supplies the value.
published: true
date: '2026-12-06T23:08:41.423Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:41.423Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/encounters.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>The service completed the operation, or the callback supplied a decision for D2RLoader to check.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>An argument or a requested encounter setting is invalid.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>2</td><td>The requested operation is not supported.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>3</td><td>No registered provider matches the given handle.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>4</td><td>A provider occupies the registration slot, or the test spawn call is not on the game thread with a current game.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>5</td><td>D2RLoader could not obtain access to the plugin in a phase that permits the operation.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>6</td><td>The provider belongs to a different plugin or to an earlier load of the plugin.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>7</td><td>The call encountered a fault, for example when it tried to write the output.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>8</td><td>D2RLoader could not access or store the registration, for example if allocation failed.</td></tr>
<tr><td><span class="d2rl-type">NotInGame</span></td><td>9</td><td>The client has no usable game, player, movement path, or room context for the test.</td></tr>
<tr><td><span class="d2rl-type">NotTerrorZone</span></td><td>10</td><td>The player's area is not an active Terror Zone.</td></tr>
<tr><td><span class="d2rl-type">NoHeraldTier</span></td><td>11</td><td>The game has no positive Herald tier for the test spawn.</td></tr>
<tr><td><span class="d2rl-type">SpawnFailed</span></td><td>12</td><td>The test spawned no monsters, or an exception interrupted boss group setup.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/encounter/register-provider">EncounterService.registerProvider</a></li>
<li><a href="/en/sdk/api/services/encounter/run-test-spawn">EncounterService.runTestSpawn</a></li>
<li><a href="/en/sdk/api/services/encounter/unregister-provider">EncounterService.unregisterProvider</a></li>
<li><a href="/en/sdk/api/types/encounters/decide-aura-fn">Encounters::DecideAuraFn</a></li>
<li><a href="/en/sdk/api/types/encounters/decide-boss-fn">Encounters::DecideBossFn</a></li>
<li><a href="/en/sdk/api/types/encounters/decide-herald-fn">Encounters::DecideHeraldFn</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/encounters">All types of D2RLPlugin/encounters.h</a></p>

