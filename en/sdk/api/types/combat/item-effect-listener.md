---
title: Combat::ItemEffectListener
description: >-
  Registers a listener for one or all effect handlers. The plugin fills this
  structure for registerItemEffectListener.
published: true
date: '2026-12-06T23:08:30.583Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:30.583Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. Set this field to ItemEffectListenerSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Registration flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">priority</span></td><td><span class="d2rl-type">int32_t</span></td><td>The order among listeners that match a handler. Higher values run first, and ties use registration order.</td></tr>
<tr><td><span class="d2rl-name">handler</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's effect handler index, from 1 to LastItemEffectHandler. Use AnyHandler to receive every handler.</td></tr>
<tr><td><span class="d2rl-name">callback</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/combat/item-effect-callback">ItemEffectCallback</a></td><td>The function that receives matching handler calls. It cannot be null.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>A plugin pointer passed to callback for each matching handler call. It can be null.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/combat/register-item-effect-listener">CombatService.registerItemEffectListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/combat">All types of D2RLPlugin/combat.h</a></p>

