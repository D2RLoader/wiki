---
title: Encounters::HeraldRequest
description: >-
  Describes a Herald spawn. D2RLoader fills it for decideHerald. The request
  pointer is valid only during the callback.
published: true
date: '2026-12-06T23:08:40.994Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:40.994Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/encounters.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. D2RLoader sets it to HeraldRequestSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>RequestForced marks a test spawn that needs a replacement. Zero marks a normal spawn.</td></tr>
<tr><td><span class="d2rl-name">act</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The act number, starting at 1. A nonzero test override takes precedence over the area's act.</td></tr>
<tr><td><span class="d2rl-name">heraldTier</span></td><td><span class="d2rl-type">int32_t</span></td><td>The game's Herald tier selected for this spawn.</td></tr>
<tr><td><span class="d2rl-name">levelId</span></td><td><span class="d2rl-type">int32_t</span></td><td>The game's level ID for the area where the Herald would spawn.</td></tr>
<tr><td><span class="d2rl-name">originalMonsterIndex</span></td><td><span class="d2rl-type">int32_t</span></td><td>The MonStats.txt row of the monster whose death triggered the Herald. D2RLoader supplies zero for a test spawn.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t[2]</span></td><td>Reserved for a later SDK release. Keep it zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/encounters/decide-herald-fn">Encounters::DecideHeraldFn</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/encounters">All types of D2RLPlugin/encounters.h</a></p>

