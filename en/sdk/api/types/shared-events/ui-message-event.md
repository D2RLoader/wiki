---
title: SharedEvents::UiMessageEvent
description: >-
  Holds the UI message that D2RLoader gives to a listener before normal
  handling.
published: true
date: '2026-12-06T23:09:18.425Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:18.425Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/shared_events.h</span></div>

<p>The event and its strings are valid only during the callback.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. D2RLoader sets it to UiMessageEventSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Message event flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">targetHash</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The native widget message target hash.</td></tr>
<tr><td><span class="d2rl-name">commandHash</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The native widget message command hash.</td></tr>
<tr><td><span class="d2rl-name">target</span></td><td><span class="d2rl-type">const char*</span></td><td>The null-terminated target name. It has at most 127 bytes before the null terminator.</td></tr>
<tr><td><span class="d2rl-name">command</span></td><td><span class="d2rl-type">const char*</span></td><td>The null-terminated command name. It has at most 127 bytes before the null terminator.</td></tr>
<tr><td><span class="d2rl-name">text</span></td><td><span class="d2rl-type">const char*</span></td><td>The null-terminated text payload, or null if no readable text payload is available. It has at most 65,535 bytes before the null terminator.</td></tr>
<tr><td><span class="d2rl-name">characterHardcoreMode</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/shared-events/character-hardcore-mode">CharacterHardcoreMode</a></td><td>The selected mode for CharacterCreate:Create. It is Unknown for other messages or if the selection cannot be read.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. D2RLoader sets this field to zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/shared-events/ui-message-callback">SharedEvents::UiMessageCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/shared-events">All types of D2RLPlugin/shared_events.h</a></p>

