---
title: Types of shared_events.h
description: >-
  The types of D2RLPlugin/shared_events.h: 8 structs, 8 enums, 4 callback types,
  1 handle.
published: true
date: '2026-12-07T01:02:53.979Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:15.606Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/shared-events/ground-item-label-event">SharedEvents::GroundItemLabelEvent</a> <span class="d2rl-new">NEW</span></td><td>Holds the current ground item label and receives edits before the game measures the label. D2RLoader fills this structure for each listener on the UI thread.</td><td>0.5.0</td></tr>
<tr><td><a href="/en/sdk/api/types/shared-events/ground-item-label-listener">SharedEvents::GroundItemLabelListener</a> <span class="d2rl-new">NEW</span></td><td>Holds the settings a plugin supplies to edit ground item labels.</td><td>0.5.0</td></tr>
<tr><td><a href="/en/sdk/api/types/shared-events/item-tooltip-edit-event">SharedEvents::ItemTooltipEditEvent</a> <span class="d2rl-new">NEW</span></td><td>Holds the text and any typed values for one item tooltip edit. D2RLoader fills this structure.</td><td>0.5.0</td></tr>
<tr><td><a href="/en/sdk/api/types/shared-events/item-tooltip-edit-listener">SharedEvents::ItemTooltipEditListener</a> <span class="d2rl-new">NEW</span></td><td>Holds the settings a plugin supplies to edit existing item tooltip text.</td><td>0.5.0</td></tr>
<tr><td><a href="/en/sdk/api/types/shared-events/item-tooltip-event">SharedEvents::ItemTooltipEvent</a></td><td>Holds one listener's text addition just before the game shows an item tooltip. D2RLoader fills this structure.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/shared-events/item-tooltip-listener">SharedEvents::ItemTooltipListener</a></td><td>Holds the settings a plugin supplies to add text to the displayed item tooltip.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/shared-events/ui-message-event">SharedEvents::UiMessageEvent</a></td><td>Holds the UI message that D2RLoader gives to a listener before normal handling.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/shared-events/ui-message-listener">SharedEvents::UiMessageListener</a></td><td>Holds the settings a plugin supplies to observe UI messages before normal handling.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Enums</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/shared-events/character-hardcore-mode">SharedEvents::CharacterHardcoreMode</a></td><td>Reports the mode selected on the character creation panel for a CharacterCreate:Create UI message.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/shared-events/item-tooltip-anchor">SharedEvents::ItemTooltipAnchor</a></td><td>Selects the tooltip line to place an item text addition next to.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/shared-events/item-tooltip-edit-part">SharedEvents::ItemTooltipEditPart</a> <span class="d2rl-new">NEW</span></td><td>Identifies which piece of the displayed item tooltip D2RLoader gives to an edit listener. D2RLoader sends line edits during formatting, then sends the body edit after adding plugin text.</td><td>0.5.0</td></tr>
<tr><td><a href="/en/sdk/api/types/shared-events/item-tooltip-fallback">SharedEvents::ItemTooltipFallback</a></td><td>Selects what to do with a tooltip addition if D2RLoader cannot find the named anchor line.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/shared-events/item-tooltip-position">SharedEvents::ItemTooltipPosition</a></td><td>Selects the visual position of an item tooltip addition.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/shared-events/item-tooltip-region">SharedEvents::ItemTooltipRegion</a></td><td>Selects the tooltip region for an addition. For an anchored addition, it selects the region for fallback placement.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/shared-events/result">SharedEvents::Result</a></td><td>Reports the result of registering or unregistering a shared event listener.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/shared-events/ui-message-action">SharedEvents::UiMessageAction</a></td><td>Tells D2RLoader whether to continue delivering a UI message after a listener returns.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Callback types</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/shared-events/ground-item-label-callback">SharedEvents::GroundItemLabelCallback</a> <span class="d2rl-new">NEW</span></td><td>Edits the text or color of a ground item label before the game measures it.</td><td>0.5.0</td></tr>
<tr><td><a href="/en/sdk/api/types/shared-events/item-tooltip-callback">SharedEvents::ItemTooltipCallback</a></td><td>Writes an addition for the displayed item tooltip. The callback sees an empty buffer for its own text.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/shared-events/item-tooltip-edit-callback">SharedEvents::ItemTooltipEditCallback</a> <span class="d2rl-new">NEW</span></td><td>Edits existing tooltip text for the displayed item or its equipped comparison. It does not run for an SDK preview.</td><td>0.5.0</td></tr>
<tr><td><a href="/en/sdk/api/types/shared-events/ui-message-callback">SharedEvents::UiMessageCallback</a></td><td>Observes a UI message before normal handling and can stop its delivery.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Handles</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">SharedEvents::ListenerHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a listener that D2RLoader registered for a plugin. Use it with the matching unregister function. InvalidHandle (zero) does not identify a listener.</td><td>0.2.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

