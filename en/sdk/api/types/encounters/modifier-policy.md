---
title: Encounters::ModifierPolicy
description: >-
  Controls extra modifiers, auras, and tier damage. The plugin fills it in a
  Herald or boss decision. Boss-native skills and existing modifiers stay in
  place.
published: true
date: '2026-12-06T23:08:41.129Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:41.129Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/encounters.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">allowedModifierMask</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Eligible MonUMod.txt IDs, one bit per ID. Use only bits in SupportedModifierMask. Zero adds no modifiers.</td></tr>
<tr><td><span class="d2rl-name">minModifiers</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The lower end of the roll for added modifiers. It cannot exceed maxModifiers. The number added can be lower if there are too few eligible modifiers or free slots.</td></tr>
<tr><td><span class="d2rl-name">maxModifiers</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The upper end of the roll for added modifiers, from 0 to 9. Zero adds no modifiers.</td></tr>
<tr><td><span class="d2rl-name">allowedAuraMask</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Eligible auras, with bit positions from AuraSkillIds. Use only bits in SupportedAuraMask. Zero allows none.</td></tr>
<tr><td><span class="d2rl-name">minAuras</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The lower end of the roll for auras. It cannot exceed maxAuras. The number selected can be lower if there are too few eligible auras.</td></tr>
<tr><td><span class="d2rl-name">maxAuras</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The upper end of the roll for auras, from 0 to 2. Zero selects no policy auras.</td></tr>
<tr><td><span class="d2rl-name">maxAuraLevel</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The level cap for policy auras, from 1 to 99. Zero keeps the policy's formula and uses the native cap of 99.</td></tr>
<tr><td><span class="d2rl-name">damageBoostPercent</span></td><td><span class="d2rl-type">int32_t</span></td><td>Added tier damage as a percentage, from 0 to 10,000. Zero disables the tier damage bonus.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/encounters/boss-decision">Encounters::BossDecision</a></li>
<li><a href="/en/sdk/api/types/encounters/herald-decision">Encounters::HeraldDecision</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/encounters">All types of D2RLPlugin/encounters.h</a></p>

