---
title: SharedEvents::ItemTooltipListener
description: >-
  Holds the settings a plugin supplies to add text to the displayed item
  tooltip.
published: true
date: '2026-12-06T23:09:17.528Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:17.528Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/shared_events.h</span></div>

<p>D2RLoader copies the settings during registration and removes the listener when its plugin unloads. A listener can unregister itself from its callback.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to at least ItemTooltipListenerSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Tooltip listener flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">priority</span></td><td><span class="d2rl-type">int32_t</span></td><td>Higher values run first. Equal priorities run in registration order. At the same position and slot, higher values appear first.</td></tr>
<tr><td><span class="d2rl-name">slot</span></td><td><span class="d2rl-type">int32_t</span></td><td>Display order at the same resolved position. Lower slots appear first. Priority and then registration order break ties.</td></tr>
<tr><td><span class="d2rl-name">region</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/shared-events/item-tooltip-region">ItemTooltipRegion</a></td><td>The region to add to at an edge or when a named anchor is missing. Zero selects Description.</td></tr>
<tr><td><span class="d2rl-name">position</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/shared-events/item-tooltip-position">ItemTooltipPosition</a></td><td>The visual position in the region or next to the named anchor. Zero selects Top.</td></tr>
<tr><td><span class="d2rl-name">anchor</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/shared-events/item-tooltip-anchor">ItemTooltipAnchor</a></td><td>The native line to place text next to. Use None (zero) for Top or Bottom.</td></tr>
<tr><td><span class="d2rl-name">fallback</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/shared-events/item-tooltip-fallback">ItemTooltipFallback</a></td><td>Placement if the named line is missing. Zero selects Omit and is required for Top or Bottom.</td></tr>
<tr><td><span class="d2rl-name">callback</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/shared-events/item-tooltip-callback">ItemTooltipCallback</a></td><td>The function that writes the tooltip addition. It must not be null.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>A plugin pointer passed unchanged to each addition callback. It can be null.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/shared-event/register-item-tooltip-listener">SharedEventService.registerItemTooltipListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/shared-events">All types of D2RLPlugin/shared_events.h</a></p>

