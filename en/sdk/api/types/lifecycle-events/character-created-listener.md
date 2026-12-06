---
title: Lifecycle::CharacterCreatedListener
description: >-
  Describes a listener for new characters. The plugin fills it and registers it
  during D2RLoaderLoadPlugin. D2RLoader removes the listener when the plugin
  unloads.
published: true
date: '2026-12-06T23:08:58.114Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:58.114Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/lifecycle_events.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. Set it to CharacterCreatedListenerSize. It must be at least CharacterCreatedListenerRequiredSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Character-created listener flags. Use zero for registration.</td></tr>
<tr><td><span class="d2rl-name">callback</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/character-created-callback">CharacterCreatedCallback</a></td><td>The function to call during new character setup. It cannot be null.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>The plugin pointer to pass to the new character callback. It may be null.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/lifecycle/register-character-created-listener">LifecycleService.registerCharacterCreatedListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/lifecycle-events">All types of D2RLPlugin/lifecycle_events.h</a></p>

