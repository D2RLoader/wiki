---
title: GameRules::Result
description: Reports the outcome of a GameRuleService call.
published: true
date: '2026-12-06T23:08:42.173Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:42.173Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/game_rules.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>D2RLoader completed the operation. A successful skill allocation query may still report that allocation is not allowed.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>A required argument is missing or an input fails validation.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>2</td><td>D2RLoader does not support an option such as nonzero town rule flags.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>3</td><td>The required game or plugin state is unavailable, or D2RLoader encountered an internal error.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>4</td><td>No requested skill record or town rule registration exists.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>5</td><td>The call came from a thread that cannot perform the operation.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>6</td><td>D2RLoader could not obtain access for the plugin.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>7</td><td>A handle no longer identifies an object in this context, or it belongs to a different plugin or load generation.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>8</td><td>D2RLoader caught a fault during the call, for example while reading a rule or writing an output.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/game-rule/can-allocate-skill">GameRuleService.canAllocateSkill</a></li>
<li><a href="/en/sdk/api/services/game-rule/get-max-sockets">GameRuleService.getMaxSockets</a></li>
<li><a href="/en/sdk/api/services/game-rule/get-runtime-max-skill-level">GameRuleService.getRuntimeMaxSkillLevel</a></li>
<li><a href="/en/sdk/api/services/game-rule/get-total-max-stack">GameRuleService.getTotalMaxStack</a></li>
<li><a href="/en/sdk/api/services/game-rule/register-town-level">GameRuleService.registerTownLevel</a></li>
<li><a href="/en/sdk/api/services/game-rule/register-town-rule">GameRuleService.registerTownRule</a></li>
<li><a href="/en/sdk/api/services/game-rule/unregister-town-rule">GameRuleService.unregisterTownRule</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/game-rules">All types of D2RLPlugin/game_rules.h</a></p>

