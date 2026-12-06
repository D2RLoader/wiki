---
title: Encounters::BossRequest
description: >-
  Describes a monster for which the provider can request a boss group. D2RLoader
  fills it for decideBoss.
published: true
date: '2026-12-06T23:08:40.254Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:40.254Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/encounters.h</span></div>

<p>A natural spawn need not be a boss to reach the callback. The plugin chooses which monsters to use for boss groups. The request pointer is valid only during the callback.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. D2RLoader sets it to BossRequestSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>RequestForced marks a HeraldBossGroup test. Zero marks natural spawn processing.</td></tr>
<tr><td><span class="d2rl-name">monsterIndex</span></td><td><span class="d2rl-type">int32_t</span></td><td>The MonStats.txt row of the spawned monster or the requested test monster.</td></tr>
<tr><td><span class="d2rl-name">heraldTier</span></td><td><span class="d2rl-type">int32_t</span></td><td>The game's current positive Herald tier.</td></tr>
<tr><td><span class="d2rl-name">levelId</span></td><td><span class="d2rl-type">int32_t</span></td><td>The game's level ID for the area of the spawn.</td></tr>
<tr><td><span class="d2rl-name">difficulty</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's difficulty number: 0 for Normal, 1 for Nightmare, or 2 for Hell.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t[2]</span></td><td>Reserved for a later SDK release. Keep it zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/encounters/decide-boss-fn">Encounters::DecideBossFn</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/encounters">All types of D2RLPlugin/encounters.h</a></p>

