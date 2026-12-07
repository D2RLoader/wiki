---
title: Item Interactions
description: Activation events for item UI surfaces.
published: true
date: '2026-12-07T00:57:59.021Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:59.021Z'
---

# Item Interactions

`ItemInteractionService` reports a logical item activation before D2R handles it. The event contains generation-safe item and player handles, the actual item container, the selected cell, keyboard modifiers, and whether the active input source is keyboard/mouse or controller. V1 emits `Activate` from proven normal inventory, Cube, personal-stash, custom-page, shared-stash, and belt controls. Shared-stash and belt events are opt-in. Set the listener's `containerMask` to `DefaultContainerMask` plus the extra container bits you need. A zero mask keeps the default inventory, Cube, personal-stash, and custom-page behavior. First check that the service table contains `supportedContainerMask`. Then request only the extra bits that field reports. Older loaders do not contain this field and support only the default containers. Vendor, trade, corpse, ground, equipment, and cursor paths remain excluded.

Callbacks run on the UI thread. Higher priority runs first; equal priorities use registration order. Return `Continue` to leave the item action alone. Return `Consume` to stop lower-priority listeners and the normal D2R action. Handles belong to the receiving plugin, and all registrations are removed automatically when that plugin unloads. See `item-interactions` for a complete listener.

