---
title: ItemInteractions::ItemInteractionListener
description: Holds the settings that a plugin supplies to registerListener.
published: true
date: '2026-12-06T23:08:56.617Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:56.617Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item_interactions.h</span></div>

<p>D2RLoader copies the settings during registration. A listener registered during loading starts when the plugin is active. D2RLoader removes the listener when the plugin unloads.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to ItemInteractionListenerSize. The minimum is 32 bytes.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Registration flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">priority</span></td><td><span class="d2rl-type">int32_t</span></td><td>The order for this listener. Higher numbers run first. Equal priorities run in registration order.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">callback</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item-interactions/item-interaction-callback">ItemInteractionCallback</a></td><td>The function to call for matching item activations. It must not be null.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>The pointer D2RLoader passes unchanged to the callback. It may be null.</td></tr>
<tr><td><span class="d2rl-name">containerMask</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The containers to receive, as bits from Items::ContainerBit. Zero or omission selects DefaultContainerMask. Before requesting SharedStash or Belt, check that the service has supportedContainerMask and reports the bit. <span class="d2rl-since">Since SDK 0.3.0</span></td></tr>
<tr><td><span class="d2rl-name">reserved2</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. Set this field to zero. <span class="d2rl-since">Since SDK 0.3.0</span></td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/item-interaction/register-listener">ItemInteractionService.registerListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item-interactions">All types of D2RLPlugin/item_interactions.h</a></p>

