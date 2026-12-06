---
title: SharedEvents::ItemTooltipEditListener
description: Holds the settings a plugin supplies to edit existing item tooltip text.
published: true
date: '2026-12-06T23:09:16.981Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:16.981Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.5.0</span><span>D2RLPlugin/shared_events.h</span></div>

<p>D2RLoader copies the settings during registration and removes the listener when its plugin unloads. A listener can unregister itself from its callback.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to at least ItemTooltipEditListenerSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Tooltip edit listener flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">priority</span></td><td><span class="d2rl-type">int32_t</span></td><td>Higher values can edit the tooltip part first. Listeners with equal priority run in registration order.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">callback</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/shared-events/item-tooltip-edit-callback">ItemTooltipEditCallback</a></td><td>The function that receives the tooltip part and can replace its text. It must not be null.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>A plugin pointer passed unchanged to each tooltip edit callback. It can be null.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/shared-event/register-item-tooltip-edit-listener">SharedEventService.registerItemTooltipEditListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/shared-events">All types of D2RLPlugin/shared_events.h</a></p>

