---
title: Lifecycle::CharacterCreatedEvent
description: >-
  Reports the creation of a new character. D2RLoader fills this structure for
  the listener. The event pointer is valid only until the listener returns.
published: true
date: '2026-12-06T23:08:57.973Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:57.973Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/lifecycle_events.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. D2RLoader sets it to CharacterCreatedEventSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Character creation event flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">player</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a></td><td>The new character's handle for the receiving plugin. Use it with ItemService during the callback.</td></tr>
<tr><td><span class="d2rl-name">playerId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The native unit ID of the new character.</td></tr>
<tr><td><span class="d2rl-name">classId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The new character's zero-based PlayerClass row.</td></tr>
<tr><td><span class="d2rl-name">level</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The new character's level. D2RLoader reports at least 1.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. D2RLoader sets this field to zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/lifecycle-events/character-created-callback">Lifecycle::CharacterCreatedCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/lifecycle-events">All types of D2RLPlugin/lifecycle_events.h</a></p>

