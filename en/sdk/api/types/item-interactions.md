---
title: Types of item_interactions.h
description: >-
  The types of D2RLPlugin/item_interactions.h: 2 structs, 5 enums, 1 callback
  type, 1 handle.
published: true
date: '2026-12-07T01:01:51.413Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:55.730Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/item-interactions/item-interaction-event">ItemInteractions::ItemInteractionEvent</a></td><td>Describes an existing item activation. D2RLoader fills this structure before normal handling of the activation.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item-interactions/item-interaction-listener">ItemInteractions::ItemInteractionListener</a></td><td>Holds the settings that a plugin supplies to registerListener.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Enums</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/item-interactions/action">ItemInteractions::Action</a></td><td>Identifies the item action that D2RLoader sends to a listener.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item-interactions/decision">ItemInteractions::Decision</a></td><td>Tells D2RLoader what to do after the plugin handles an item activation.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item-interactions/input-source">ItemInteractions::InputSource</a></td><td>Describes the input method that D2RLoader reads from the root UI panel.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item-interactions/modifier">ItemInteractions::Modifier</a> <span class="d2rl-native" title="Native (D2R)">D2R</span></td><td>Gives the game bits for the modifier keys reported with an item activation.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/item-interactions/result">ItemInteractions::Result</a></td><td>Reports the outcome of registering or removing a listener.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Callback types</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/item-interactions/item-interaction-callback">ItemInteractions::ItemInteractionCallback</a></td><td>Receives an item activation before normal handling. D2RLoader calls listeners from the highest priority to the lowest, and listeners with the same priority in registration order.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Handles</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">ItemInteractions::ListenerHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a listener that D2RLoader registered for a plugin. Pass it to unregisterListener to remove the listener. InvalidHandle does not identify a listener.</td><td>0.2.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

