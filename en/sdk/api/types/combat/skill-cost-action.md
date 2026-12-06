---
title: Combat::SkillCostAction
description: >-
  Selects who pays the cost of a skill. The listener can change this action only
  in Payment. In either phase, an unlisted action causes D2RLoader to ignore all
  edits from that call.
published: true
date: '2026-12-06T23:08:32.206Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:32.206Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Native</span></td><td>0</td><td>Let D2RLoader apply the payment rules to the cost and resource selected by the listeners.</td></tr>
<tr><td><span class="d2rl-type">Handled</span></td><td>1</td><td>The plugin handles payment. D2RLoader does not pay the cost and does not call any later payment listeners.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/combat/skill-cost-event">Combat::SkillCostEvent</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/combat">All types of D2RLPlugin/combat.h</a></p>

