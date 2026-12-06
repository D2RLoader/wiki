---
title: Encounters::Aura
description: >-
  Describes one aura slot. D2RLoader supplies the initial choice and the plugin
  can supply a different choice.
published: true
date: '2026-12-06T23:08:39.689Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:39.689Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/encounters.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">skillId</span></td><td><span class="d2rl-type">int32_t</span></td><td>The aura's Skills.txt row. Use -1 to skip this slot. This does not remove a previously assigned aura.</td></tr>
<tr><td><span class="d2rl-name">level</span></td><td><span class="d2rl-type">int32_t</span></td><td>The aura's skill level, from 1 to 99. D2RLoader ignores the level if skillId is -1.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/encounters/aura-decision">Encounters::AuraDecision</a></li>
<li><a href="/en/sdk/api/types/encounters/aura-request">Encounters::AuraRequest</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/encounters">All types of D2RLPlugin/encounters.h</a></p>

