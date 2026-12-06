---
title: Combat::ItemEffectAction
description: >-
  Selects whether an item or skill effect handler runs. The listener can change
  this action. If a listener sets an unlisted action, D2RLoader ignores the
  edit.
published: true
date: '2026-12-06T23:08:30.155Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:30.155Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Native</span></td><td>0</td><td>Run the handler as usual.</td></tr>
<tr><td><span class="d2rl-type">Skip</span></td><td>1</td><td>Skip the handler and do not call any later listeners. The skipped handler returns zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/combat/item-effect-event">Combat::ItemEffectEvent</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/combat">All types of D2RLPlugin/combat.h</a></p>

