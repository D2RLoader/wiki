---
title: Encounters::AuraDecision
description: >-
  Holds the aura choices after decideAura. D2RLoader fills it with the request's
  choices before the callback.
published: true
date: '2026-12-06T23:08:39.842Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:39.842Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/encounters.h</span></div>

<p>Change the choices and return Success to use them. An invalid choice or a different result keeps the initial choices if play continues. The decision pointer is valid only during the callback.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. D2RLoader sets it to AuraDecisionSize. Keep it at least this large to change the choices.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for a later SDK release. Keep it zero.</td></tr>
<tr><td><span class="d2rl-name">auras</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/encounters/aura">Aura[2]</a></td><td>The primary and secondary choices, in that order. D2RLoader accepts both entries or keeps both initial choices. A plugin can supply a secondary aura even for a monster that is not a Herald and has no modifier policy.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/encounters/decide-aura-fn">Encounters::DecideAuraFn</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/encounters">All types of D2RLPlugin/encounters.h</a></p>

