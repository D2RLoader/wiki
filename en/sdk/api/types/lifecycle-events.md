---
title: Types of lifecycle_events.h
description: >-
  The types of D2RLPlugin/lifecycle_events.h: 9 structs, 3 enums, 4 callback
  types, 1 handle.
published: true
date: '2026-12-06T23:08:57.620Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:57.620Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/lifecycle-events/character-created-event">Lifecycle::CharacterCreatedEvent</a></td><td>Reports the creation of a new character. D2RLoader fills this structure for the listener. The event pointer is valid only until the listener returns.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/lifecycle-events/character-created-listener">Lifecycle::CharacterCreatedListener</a></td><td>Describes a listener for new characters. The plugin fills it and registers it during D2RLoaderLoadPlugin. D2RLoader removes the listener when the plugin unloads.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/lifecycle-events/data-tables-loaded-event">Lifecycle::DataTablesLoadedEvent</a></td><td>Reports a completed data-table load. D2RLoader fills this structure for the listener. The event pointer is valid only until the listener returns.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/lifecycle-events/data-tables-loaded-listener">Lifecycle::DataTablesLoadedListener</a></td><td>Describes a listener for completed data-table loads. The plugin fills it and registers it during D2RLoaderLoadPlugin.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/lifecycle-events/gameplay-event">Lifecycle::GameplayEvent</a></td><td>Holds one local gameplay notification. D2RLoader fills this structure for the listener.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/lifecycle-events/gameplay-event-listener">Lifecycle::GameplayEventListener</a></td><td>Describes one gameplay listener. Register one structure per event kind during D2RLoaderLoadPlugin. D2RLoader removes the listeners when the plugin unloads.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/lifecycle-events/monster-death-event">Lifecycle::MonsterDeathEvent</a></td><td>Holds a snapshot of the monster death. D2RLoader fills it before processing the drop and delivers it after the drop. The event pointer is valid only until the listener returns.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/lifecycle-events/monster-death-listener">Lifecycle::MonsterDeathListener</a></td><td>Describes a monster-death listener. The plugin fills it and registers it during D2RLoaderLoadPlugin. D2RLoader removes the listener when the plugin unloads.</td><td>0.3.0</td></tr>
<tr><td><a href="/en/sdk/api/types/lifecycle-events/unit-identity">Lifecycle::UnitIdentity</a></td><td>Holds a copy of a unit's identity. D2RLoader fills it from the game unit without exposing a pointer to that unit.</td><td>0.3.0</td></tr>
</tbody></table>

<h2>Enums</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/lifecycle-events/gameplay-event-kind">Lifecycle::GameplayEventKind</a></td><td>Selects one of the local gameplay events that D2RLoader observes on the client.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/lifecycle-events/result">Lifecycle::Result</a></td><td>Reports the outcome of registering or removing a lifecycle listener.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/lifecycle-events/unit-type">Lifecycle::UnitType</a> <span class="d2rl-native" title="Native (D2R)">D2R</span></td><td>Identifies the kind of unit in a unit identity. The unit values match D2R's native unit types.</td><td>0.3.0</td></tr>
</tbody></table>

<h2>Callback types</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/lifecycle-events/character-created-callback">Lifecycle::CharacterCreatedCallback</a></td><td>Receives a new character during server setup. D2RLoader does not send this event for a loaded character.</td><td>0.4.0</td></tr>
<tr><td><a href="/en/sdk/api/types/lifecycle-events/data-tables-loaded-callback">Lifecycle::DataTablesLoadedCallback</a></td><td>Receives notice that D2RLoader finished loading and processing the data tables.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/lifecycle-events/gameplay-event-callback">Lifecycle::GameplayEventCallback</a></td><td>Receives a gameplay event of the kind the plugin registered. D2RLoader calls listeners in registration order.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/lifecycle-events/monster-death-callback">Lifecycle::MonsterDeathCallback</a></td><td>Observes a monster death after D2R processes the normal drop. D2RLoader calls the listener inline on the authoritative server thread. Use it only to observe the death. Return quickly.</td><td>0.3.0</td></tr>
</tbody></table>

<h2>Handles</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Lifecycle::ListenerHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a listener that D2RLoader registered for the plugin. Use it with the matching unregister function. InvalidHandle does not identify a listener.</td><td>0.2.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

