---
title: SharedEvents::ItemTooltipEditEvent
description: >-
  Holds the text and any typed values for one item tooltip edit. D2RLoader fills
  this structure.
published: true
date: '2026-12-06T23:09:16.824Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:16.824Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.5.0</span><span>D2RLPlugin/shared_events.h</span></div>

<p>Text uses native storage order. The game renders body lines from bottom to top. Each listener sees the preceding valid edit. A fault or invalid edit keeps the preceding text. The event and its buffers are valid only during the callback.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. D2RLoader sets it to ItemTooltipEditEventSize.</td></tr>
<tr><td><span class="d2rl-name">part</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/shared-events/item-tooltip-edit-part">ItemTooltipEditPart</a></td><td>Identifies the body or the kind of line this event holds.</td></tr>
<tr><td><span class="d2rl-name">item</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a></td><td>The handle of the displayed or compared item for this plugin, or InvalidItemHandle if no handle is available.</td></tr>
<tr><td><span class="d2rl-name">text</span></td><td><span class="d2rl-type">const char*</span></td><td>The current null-terminated text. It can include the preceding listener's replacement.</td></tr>
<tr><td><span class="d2rl-name">length</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of bytes of current text, excluding the null terminator.</td></tr>
<tr><td><span class="d2rl-name">statId</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The native stat ID for Stat. D2RLoader sets this field to zero for other parts.</td></tr>
<tr><td><span class="d2rl-name">statParameter</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The full native stat parameter for Stat. D2RLoader sets this field to zero for other parts.</td></tr>
<tr><td><span class="d2rl-name">value</span></td><td><span class="d2rl-type">int32_t</span></td><td>The value in the source item's stored units for Stat, or the item's defense in display units for Defense. For WeaponDamage, this is the lower displayed damage value. For Body it is zero.</td></tr>
<tr><td><span class="d2rl-name">secondValue</span></td><td><span class="d2rl-type">int32_t</span></td><td>The upper displayed damage value for WeaponDamage. It can equal value. It is zero for other parts.</td></tr>
<tr><td><span class="d2rl-name">hasBounds</span></td><td><span class="d2rl-type">uint32_t</span></td><td>1 if the current Stat or Defense line has verified bounds. 0 if bounds are unavailable or for other parts.</td></tr>
<tr><td><span class="d2rl-name">minimum</span></td><td><span class="d2rl-type">int32_t</span></td><td>The verified lower bound, in the same units as value. It is zero if hasBounds is zero.</td></tr>
<tr><td><span class="d2rl-name">maximum</span></td><td><span class="d2rl-type">int32_t</span></td><td>The verified upper bound, in the same units as value. It can equal minimum. It is zero if hasBounds is zero.</td></tr>
<tr><td><span class="d2rl-name">replacement</span></td><td><span class="d2rl-type">char*</span></td><td>The initially empty buffer for a UTF-8 replacement. Write a null-terminated string without embedded null bytes. Do not change the pointer.</td></tr>
<tr><td><span class="d2rl-name">replacementLength</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Set this to the replacement length in bytes, excluding the null terminator. Leave it at zero to keep the text.</td></tr>
<tr><td><span class="d2rl-name">replacementCapacity</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The replacement buffer size in bytes, including room for the null terminator. D2RLoader sets it for the current part. Do not change it.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/shared-events/item-tooltip-edit-callback">SharedEvents::ItemTooltipEditCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/shared-events">All types of D2RLPlugin/shared_events.h</a></p>

