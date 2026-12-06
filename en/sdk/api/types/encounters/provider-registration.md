---
title: Encounters::ProviderRegistration
description: >-
  Describes the encounter callbacks and their user data. The plugin fills it
  before calling registerProvider. D2RLoader copies the callback pointers and
  userData. It does not keep a pointer to this structure.
published: true
date: '2026-12-06T23:08:41.270Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:41.270Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/encounters.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. Set it to ProviderRegistrationSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Registration flags. D2RLoader does not read this field. Set it to zero.</td></tr>
<tr><td><span class="d2rl-name">decideHerald</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/encounters/decide-herald-fn">DecideHeraldFn</a></td><td>The function that chooses a Herald replacement. It must not be null.</td></tr>
<tr><td><span class="d2rl-name">decideBoss</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/encounters/decide-boss-fn">DecideBossFn</a></td><td>The function that chooses changes to a monster and its clones. It must not be null.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>An optional plugin pointer that D2RLoader passes unchanged to all three callbacks. It may be null.</td></tr>
<tr><td><span class="d2rl-name">decideAura</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/encounters/decide-aura-fn">DecideAuraFn</a></td><td>The optional function that chooses auras. Use null for no override. D2RLoader reads it only with plugin ABI 5 or newer. <span class="d2rl-since">Since SDK 0.4.0</span></td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint64_t</span></td><td>Reserved for a later SDK release. Keep it zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/encounter/register-provider">EncounterService.registerProvider</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/encounters">All types of D2RLPlugin/encounters.h</a></p>

