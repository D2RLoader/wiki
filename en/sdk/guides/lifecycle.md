---
title: Lifecycle
description: Events for completed table loads and gameplay changes.
published: true
date: '2026-12-07T00:57:57.703Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:57.703Z'
---

# Lifecycle

`LifecycleService` sends one `DataTablesLoadedEvent` after every completed table load, including later reloads. Register listeners while the plugin loads. D2RLoader runs them during a game update, in registration order, after stock tables, plugin tables, and its own processing are ready. Keep callbacks short.

The revision starts at 1 and changes after each load. The event pointer is valid only until the listener returns. D2RLoader removes listeners when the plugin unloads. A listener may unregister itself to stop future calls. If another call unregisters a listener while it is running, that call waits for it to finish. The plugin should still check the state of each custom table it owns.

The same service reports game join and leave, local-player readiness, act and area changes, town entry and exit, character-level changes, quest completion, and resurrection. UI callbacks run in registration order. Immediately after `LocalPlayerReady`, the initial `ActChanged` and `LevelChanged` use `-1` as the previous value. `TownChanged` comes after the `LevelChanged` event that caused it. Its current value is `1` in an act town and `0` outside, and the first one after `LocalPlayerReady` uses `-1` as the previous value. A move between two levels outside town sends no `TownChanged`. A quest event is emitted only when its `PrimaryGoalDone` flag changes from false to true; existing completions are baselined when the player becomes ready. Its difficulty and zero-based quest-state row are in the event. Register one listener for each event you need while the plugin loads. A new game session makes player and item handles from the old game invalid.

Monster-death listeners are separate because they run on the authoritative server thread, not the UI thread. The event is sent after D2R handles the normal drop. It contains copied game, level, monster, and direct-killer identities. The killer may be a player, monster, missile, or another unit type. A missing killer uses `UnitType::Invalid` and `InvalidUnitId`. The callback is for observation only. Keep it short and queue later work when needed.

Character-created listeners also run on the authoritative game thread. D2R sends the event once when it sets up a new character, after it gives the charstats.txt start items and before the first save. A loaded character does not send it. During the callback, `ItemService` calls with the event's `player` handle work, so a plugin can give more start items. For example, CharmInv creates its `charminvstart` items there. The client gets these items when the character joins, together with the charstats.txt start items, not at the call. The character has no room yet, so a create on the ground returns `Unavailable`. These functions are optional. Check `HasLifecycleServiceField(service, LifecycleServiceCharacterCreatedFieldEnd)` before you use them.

