---
title: StatService
description: The 5 functions of StatService, declared in D2RLPlugin/stats.h.
published: true
date: '2026-12-06T23:08:22.056Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:22.056Z'
---

<table class="d2rl-functions"><thead><tr><th>Function</th><th>What it does</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/stat/read-unit-stat">readUnitStat</a></td><td>Reads one stat layer from a game unit, including a client copy.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/stat/refresh-unit-stat">refreshUnitStat</a></td><td>Recalculates all layers of one stat on a player or monster, including a client copy.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/stat/register-stat-rule">registerStatRule</a></td><td>Registers a rule that changes the effective value of one stat for players or monsters. A rule does not change the base value or the saved character.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/stat/set-unit-stat">setUnitStat</a></td><td>Sets the base value of one stat layer on a server unit.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/stat/unregister-stat-rule">unregisterStatRule</a></td><td>Removes a stat rule. The game uses the remaining rules the next time it calculates the stat.</td><td>0.4.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/stats">The types of D2RLPlugin/stats.h</a></p>

