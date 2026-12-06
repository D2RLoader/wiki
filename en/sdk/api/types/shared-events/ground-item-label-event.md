---
title: SharedEvents::GroundItemLabelEvent
description: >-
  Holds the current ground item label and receives edits before the game
  measures the label. D2RLoader fills this structure for each listener on the UI
  thread.
published: true
date: '2026-12-06T23:09:16.103Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:16.103Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.5.0</span><span>D2RLPlugin/shared_events.h</span></div>

<p>The event and its buffers are valid only during the callback. Each listener sees the preceding valid text and palette edit. A fault or invalid edit keeps the preceding text and palette. To change only the palette, leave replacementLength at zero. The retained text must be valid UTF-8 and fit in replacementCapacity, including the null terminator.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. D2RLoader sets it to GroundItemLabelEventSize.</td></tr>
<tr><td><span class="d2rl-name">quality</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The native item quality value, the same value as ItemInfo::quality.</td></tr>
<tr><td><span class="d2rl-name">item</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a></td><td>The handle of the ground item for this plugin, or InvalidItemHandle if no handle is available.</td></tr>
<tr><td><span class="d2rl-name">text</span></td><td><span class="d2rl-type">const char*</span></td><td>The current localized label, without its outer color marker, as a null-terminated string.</td></tr>
<tr><td><span class="d2rl-name">length</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The length of the current label in UTF-8 bytes, excluding the null terminator.</td></tr>
<tr><td><span class="d2rl-name">socketCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The item's socket count. D2RLoader reports zero if the native count is not positive.</td></tr>
<tr><td><span class="d2rl-name">ethereal</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Whether the native Ethereal item flag is set. D2RLoader writes 1 if it is set and 0 if it is clear.</td></tr>
<tr><td><span class="d2rl-name">palette</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The current native font palette index. To change the outer label color, set it to a value from 0 to 38.</td></tr>
<tr><td><span class="d2rl-name">replacement</span></td><td><span class="d2rl-type">char*</span></td><td>The initially empty buffer for a UTF-8 replacement. Write a null-terminated string without embedded null bytes. Do not change the pointer.</td></tr>
<tr><td><span class="d2rl-name">replacementLength</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Set this to the replacement length in bytes, excluding the null terminator. Leave it at zero to keep the text.</td></tr>
<tr><td><span class="d2rl-name">replacementCapacity</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The replacement buffer size in bytes, including room for the null terminator. D2RLoader sets it to 124. Do not change it.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/shared-events/ground-item-label-callback">SharedEvents::GroundItemLabelCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/shared-events">All types of D2RLPlugin/shared_events.h</a></p>

