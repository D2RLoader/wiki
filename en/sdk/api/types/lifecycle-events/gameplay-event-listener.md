---
title: Lifecycle::GameplayEventListener
description: >-
  Describes one gameplay listener. Register one structure per event kind during
  D2RLoaderLoadPlugin. D2RLoader removes the listeners when the plugin unloads.
published: true
date: '2026-12-06T23:08:59.102Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:59.102Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/lifecycle_events.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. Set it to GameplayEventListenerSize. It must be at least GameplayEventListenerRequiredSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Gameplay listener flags. Registration rejects nonzero values.</td></tr>
<tr><td><span class="d2rl-name">kind</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/gameplay-event-kind">GameplayEventKind</a></td><td>The event kind to receive. Registration returns Unsupported for an unknown kind, such as TownChanged on older versions.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. Registration requires zero.</td></tr>
<tr><td><span class="d2rl-name">callback</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/gameplay-event-callback">GameplayEventCallback</a></td><td>The function to call for the selected gameplay event. It cannot be null.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>The plugin pointer to pass with each matching gameplay event. It may be null.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/lifecycle/register-gameplay-event-listener">LifecycleService.registerGameplayEventListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/lifecycle-events">All types of D2RLPlugin/lifecycle_events.h</a></p>

