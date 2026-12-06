---
title: Encounters::DecideBossFn
description: >-
  Chooses changes for a natural monster spawn in an active Terror Zone with a
  positive Herald tier. The host also calls it for HeraldBossGroup tests.
published: true
date: '2026-12-06T23:08:40.550Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:40.550Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/encounters/result">Result</a> Encounters::DecideBossFn( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/encounters/boss-request">const BossRequest*</a> request, <a class="d2rl-type" href="/en/sdk/api/types/encounters/boss-decision">BossDecision*</a> decision, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Called on the game thread</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/encounters.h</span></div>

<p>A failure leaves a natural spawn unchanged and rejects a HeraldBossGroup test. D2RLoader does not check the calling thread on the natural spawn path.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the provider.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/encounters/boss-request">const BossRequest*</a> request<br>The monster and area details. This pointer is valid only during the callback.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/encounters/boss-decision">BossDecision*</a> decision<br>The group settings to fill. This pointer is valid only during the callback.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">void*</span> userData<br>The pointer from ProviderRegistration. It may be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/encounters/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader checks the decision and uses it if valid.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>D2RLoader ignores the decision.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>D2RLoader ignores the decision.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>D2RLoader ignores the decision.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>D2RLoader ignores the decision.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader ignores the decision.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>D2RLoader ignores the decision.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader reports a plugin failure. During active gameplay this triggers a crash report.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader ignores the decision.</td></tr>
<tr><td><span class="d2rl-type">NotInGame</span></td><td>D2RLoader ignores the decision.</td></tr>
<tr><td><span class="d2rl-type">NotTerrorZone</span></td><td>D2RLoader ignores the decision.</td></tr>
<tr><td><span class="d2rl-type">NoHeraldTier</span></td><td>D2RLoader ignores the decision.</td></tr>
<tr><td><span class="d2rl-type">SpawnFailed</span></td><td>D2RLoader ignores the decision.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/encounters/provider-registration">Encounters::ProviderRegistration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/encounters">All types of D2RLPlugin/encounters.h</a></p>

