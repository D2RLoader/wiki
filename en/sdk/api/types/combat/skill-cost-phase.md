---
title: Combat::SkillCostPhase
description: >-
  Identifies which part of skill cost handling raised the event. D2RLoader sets
  this value.
published: true
date: '2026-12-06T23:08:32.772Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:32.772Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Check</span></td><td>0</td><td>The game checks whether the player can pay before the skill starts. D2RLoader ignores changes to action.</td></tr>
<tr><td><span class="d2rl-type">Payment</span></td><td>1</td><td>The game is about to pay the cost. The listener can take responsibility for paying it.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/combat/skill-cost-event">Combat::SkillCostEvent</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/combat">All types of D2RLPlugin/combat.h</a></p>

