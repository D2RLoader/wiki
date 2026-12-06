---
title: Encounters::AuraRequest
description: >-
  Describes the aura choices for a unique monster with Aura Enchanted. D2RLoader
  fills it for decideAura.
published: true
date: '2026-12-06T23:08:39.981Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:39.981Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/encounters.h</span></div>

<p>The game can roll again for the same monster, for example when it binds a demon or loads a saved bound demon. Use only the request to choose auras, for example by using seed for a weighted roll. The request and its game and unit pointers are valid only during the callback.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. D2RLoader sets it to AuraRequestSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>AuraRequestBound means the Bind Demon replacement rule applies. AuraRequestHerald marks a Herald. AuraRequestHasPolicy means the initial aura choices came from a ModifierPolicy.</td></tr>
<tr><td><span class="d2rl-name">unitId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's unit ID for this monster.</td></tr>
<tr><td><span class="d2rl-name">classId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The monster's class ID, which identifies its MonStats.txt row.</td></tr>
<tr><td><span class="d2rl-name">monsterLevel</span></td><td><span class="d2rl-type">int32_t</span></td><td>The monster's level stat, with a minimum of 1.</td></tr>
<tr><td><span class="d2rl-name">seed</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The seed for the initial aura choice. The native rule uses the name seed. The policy roll uses the exclusive OR of unitId and the game's initial seed.</td></tr>
<tr><td><span class="d2rl-name">game</span></td><td><span class="d2rl-type">void*</span></td><td>A borrowed pointer to the host's D2R::Game::Game.</td></tr>
<tr><td><span class="d2rl-name">unit</span></td><td><span class="d2rl-type">void*</span></td><td>A borrowed pointer to the monster's D2R::Game::Unit.</td></tr>
<tr><td><span class="d2rl-name">nativeAuras</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/encounters/aura">Aura[2]</a></td><td>The initial choices from the retail rule or the modifier policy. Slot 0 is the primary aura. Slot 1 can hold a secondary aura for a Herald or when a modifier policy is present.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t[2]</span></td><td>Reserved for a later SDK release. Keep it zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/encounters/decide-aura-fn">Encounters::DecideAuraFn</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/encounters">All types of D2RLPlugin/encounters.h</a></p>

