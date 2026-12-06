---
title: Combat::Result
description: Reports the outcome of registering or unregistering a combat listener.
published: true
date: '2026-12-06T23:08:32.039Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:32.039Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>D2RLoader registered or removed the listener.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>A required argument is missing or an input fails validation.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>2</td><td>A registration has nonzero flags or a nonzero reserved field.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>3</td><td>D2RLoader could not complete the operation because of an internal error.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>4</td><td>The handle does not identify a registered listener.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>5</td><td>D2RLoader could not obtain access for the plugin in its current phase.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>6</td><td>The handle belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>7</td><td>D2RLoader caught a fault during registration, for example while reading input or writing the handle.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/combat/register-crushing-blow-listener">CombatService.registerCrushingBlowListener</a></li>
<li><a href="/en/sdk/api/services/combat/register-damage-listener">CombatService.registerDamageListener</a></li>
<li><a href="/en/sdk/api/services/combat/register-item-effect-listener">CombatService.registerItemEffectListener</a></li>
<li><a href="/en/sdk/api/services/combat/register-proc-cast-listener">CombatService.registerProcCastListener</a></li>
<li><a href="/en/sdk/api/services/combat/register-reflected-damage-listener">CombatService.registerReflectedDamageListener</a></li>
<li><a href="/en/sdk/api/services/combat/register-skill-cost-listener">CombatService.registerSkillCostListener</a></li>
<li><a href="/en/sdk/api/services/combat/register-timed-state-listener">CombatService.registerTimedStateListener</a></li>
<li><a href="/en/sdk/api/services/combat/unregister-listener">CombatService.unregisterListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/combat">All types of D2RLPlugin/combat.h</a></p>

