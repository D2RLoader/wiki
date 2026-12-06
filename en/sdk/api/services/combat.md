---
title: CombatService
description: The 8 functions of CombatService, declared in D2RLPlugin/combat.h.
published: true
date: '2026-12-06T22:23:19.408Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:23:19.408Z'
---

<table class="d2rl-functions"><thead><tr><th>Function</th><th>What it does</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/combat/register-crushing-blow-listener">registerCrushingBlowListener</a></td><td>Registers a listener that can change how much life Crushing Blow removes.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/combat/register-damage-listener">registerDamageListener</a></td><td>Registers a listener that can change one damage type of a hit after resistance and absorb, before the hit total.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/combat/register-item-effect-listener">registerItemEffectListener</a></td><td>Registers a listener that can skip a game effect handler before it runs.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/combat/register-proc-cast-listener">registerProcCastListener</a></td><td>Registers a listener that can cancel an item skill proc and receive its result.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/combat/register-reflected-damage-listener">registerReflectedDamageListener</a></td><td>Registers a listener that can change damage an item stat returns to the attacker before the game applies it.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/combat/register-skill-cost-listener">registerSkillCostListener</a></td><td>Registers a listener that can change the cost of a player's skill during Check and Payment.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/combat/register-timed-state-listener">registerTimedStateListener</a></td><td>Registers a listener that can change a timed state after curse resistance and immunity checks. This includes Open Wounds, Slow, curses, burn, and poison.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/combat/unregister-listener">unregisterListener</a></td><td>Removes a combat listener that belongs to the calling plugin.</td><td>0.4.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/combat">The types of D2RLPlugin/combat.h</a></p>

