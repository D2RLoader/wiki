---
title: SharedEvents::ItemTooltipEvent
description: >-
  Holds one listener's text addition just before the game shows an item tooltip.
  D2RLoader fills this structure.
published: true
date: '2026-12-06T23:09:17.255Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:17.255Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/shared_events.h</span></div>

<p>Item text starts in neutral white so it does not inherit a requirement or property color. An inline D2R color marker can change it. The event and text buffer are valid only during the callback on the UI thread.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. D2RLoader sets it to ItemTooltipEventSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Event flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">item</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a></td><td>The handle of the item for this plugin, or InvalidItemHandle if D2RLoader could not supply a handle.</td></tr>
<tr><td><span class="d2rl-name">text</span></td><td><span class="d2rl-type">char*</span></td><td>An initially empty buffer for only this listener's addition. Write UTF-8 in visual order, top to bottom. Do not change the pointer.</td></tr>
<tr><td><span class="d2rl-name">length</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of bytes written, excluding the null terminator. Set it below capacity and terminate text at that offset. Leave it at zero to add nothing.</td></tr>
<tr><td><span class="d2rl-name">capacity</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The buffer size in bytes, including room for the null terminator. D2RLoader sets it to 65,536. Do not change it.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/shared-events/item-tooltip-callback">SharedEvents::ItemTooltipCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/shared-events">All types of D2RLPlugin/shared_events.h</a></p>

