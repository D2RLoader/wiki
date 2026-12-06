---
title: Lifecycle::MonsterDeathListener
description: >-
  Describes a monster-death listener. The plugin fills it and registers it
  during D2RLoaderLoadPlugin. D2RLoader removes the listener when the plugin
  unloads.
published: true
date: '2026-12-06T23:08:59.538Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:59.538Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/lifecycle_events.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. Set it to MonsterDeathListenerSize. It must be at least MonsterDeathListenerRequiredSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Monster-death listener flags. Set this field to zero before registration.</td></tr>
<tr><td><span class="d2rl-name">callback</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/monster-death-callback">MonsterDeathCallback</a></td><td>The function to call after D2R processes a monster's normal drop. It cannot be null.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>The plugin pointer to pass with each monster-death event. It may be null.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/lifecycle/register-monster-death-listener">LifecycleService.registerMonsterDeathListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/lifecycle-events">All types of D2RLPlugin/lifecycle_events.h</a></p>

