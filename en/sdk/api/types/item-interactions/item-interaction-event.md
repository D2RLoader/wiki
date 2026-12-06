---
title: ItemInteractions::ItemInteractionEvent
description: >-
  Describes an existing item activation. D2RLoader fills this structure before
  normal handling of the activation.
published: true
date: '2026-12-06T23:08:56.452Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:56.452Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item_interactions.h</span></div>

<p>Events cover supported inventory, Cube, personal stash, custom page, shared stash, and belt controls. D2RLoader sends shared stash and belt events only to listeners that request them. Vendor, trade, corpse, ground, equipment, and cursor interactions do not produce these events.</p>

<p>The event pointer is valid only during the callback. The player and item handles belong to the receiving plugin.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. D2RLoader sets it to ItemInteractionEventSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Event flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">player</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a></td><td>The handle of the player who activated the item. For shared stash, this is the local player.</td></tr>
<tr><td><span class="d2rl-name">item</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a></td><td>The handle of the existing item that the player activated.</td></tr>
<tr><td><span class="d2rl-name">action</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item-interactions/action">Action</a></td><td>The action that produced this event. D2RLoader currently sets it to Activate.</td></tr>
<tr><td><span class="d2rl-name">inputSource</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item-interactions/input-source">InputSource</a></td><td>The input method reported by the root UI panel at dispatch.</td></tr>
<tr><td><span class="d2rl-name">modifiers</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game key state masked to the Shift, Control, and Alt bits. Zero means none of these keys is down.</td></tr>
<tr><td><span class="d2rl-name">container</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/item/item-container">Items::ItemContainer</a></td><td>The SDK container in which the item was activated.</td></tr>
<tr><td><span class="d2rl-name">inventoryPage</span></td><td><span class="d2rl-type">int32_t</span></td><td>The game's inventory page number for the item. For a belt event, D2RLoader sets it to the game's Belt page (5).</td></tr>
<tr><td><span class="d2rl-name">cellX</span></td><td><span class="d2rl-type">int32_t</span></td><td>The activated column in the inventory grid. For a belt event, this is the slot number modulo four.</td></tr>
<tr><td><span class="d2rl-name">cellY</span></td><td><span class="d2rl-type">int32_t</span></td><td>The activated row in the inventory grid. For a belt event, this is the slot number divided by four, rounded down.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/item-interactions/item-interaction-callback">ItemInteractions::ItemInteractionCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item-interactions">All types of D2RLPlugin/item_interactions.h</a></p>

