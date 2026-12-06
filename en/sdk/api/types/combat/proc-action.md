---
title: Combat::ProcAction
description: >-
  Selects what happens to a pending item skill cast. The listener can change
  this action while the result is Pending. If a listener sets an unlisted
  action, D2RLoader ignores the edit.
published: true
date: '2026-12-06T23:08:30.866Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:30.866Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Native</span></td><td>0</td><td>Let D2RLoader continue to the cast if no later listener cancels it.</td></tr>
<tr><td><span class="d2rl-type">Cancel</span></td><td>1</td><td>Do not cast the skill. Do not call any later listeners for Pending. The final result is Cancelled.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/combat/proc-cast-event">Combat::ProcCastEvent</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/combat">All types of D2RLPlugin/combat.h</a></p>

