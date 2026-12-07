---
title: Shared UI Events
description: Tooltip, ground-label, and panel-message events.
published: true
date: '2026-12-07T00:57:58.931Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:58.931Z'
---

# Shared UI Events

`SharedEventService` provides tooltip, ground-label, and panel-message events. An item tooltip addition listener fills a small UTF-8 buffer with the text it wants to add. Choose `Description`, `Attributes`, or `ActionFooter`, then place the text at the top or bottom. Attribute text may also go above or below one of these D2R fields: Defense, Damage, Chance to Block, Durability, Quantity, Strength, Dexterity, or Level requirement, Attack Speed, or Sockets. If the field is missing, omit the text or move it to the top or bottom of that section.

Write text in the order it should appear. D2RLoader handles D2R's reversed item text internally. New item text starts in neutral white so it cannot inherit a color from nearby text. An inline D2R color marker can change it. Lower slots appear first when several additions use the same position. Higher priority runs first; equal priorities use registration order.

UI-message listeners receive copied target, command, and text values. They may consume D2R messages or widget actions before normal panel handling. Plugin targets reach these listeners before D2R can discard an unknown target. `CharacterCreate:Create` also reports whether the selected character is Hardcore or Softcore; other UI messages report `Unknown`. D2RLoader runs these listeners during UI updates. Listeners may unregister themselves. D2RLoader removes them when the plugin unloads.

To edit item labels on the ground, check `HasSharedEventServiceField` with `SharedEventServiceGroundItemLabelFieldEnd`, then call `registerGroundItemLabelListener`. The listener receives the localized name, item quality, ethereal flag, actual socket count, and color palette index before D2R measures the label. The `item` handle belongs to the receiving plugin. This event does not change loot filtering or inventory names.

For example, to show the actual socket count, copy the name into `replacement` and append the count. Set `replacementLength` to the number of UTF-8 bytes before the final null byte. Use `replacementCapacity` as the buffer limit. It includes the null byte. Leave `replacementLength` at zero to keep the current name. Set `palette` to change only its color. The retained name must fit in `replacementCapacity`, including its null byte. A fault or invalid edit keeps the preceding text and color. Higher priorities run first, and equal priorities run in registration order. Each listener sees the preceding valid edit. The text and replacement pointers are valid only during the callback.

To edit existing item tooltip text, check `HasSharedEventServiceField` with `SharedEventServiceItemTooltipEditFieldEnd`, then call `registerItemTooltipEditListener`. This runs on the UI thread for the displayed item and the item in its equipped comparison. Each event gives the receiving plugin its own item handle. It does not change the item or the result of an explicit SDK tooltip preview.

- `Stat` gives the stat ID, its full parameter, and the actual stored value. If `hasBounds` is 1, `minimum` and `maximum` give the verified bounds. They may be equal. The callback can receive bounds even when the tooltip hides ranges. Crafted items and items with socketed jewels have `hasBounds` set to 0 because their full ranges cannot be verified. Grouped lines can be edited through `Body`.
- `Defense` gives the value in display units and supplies bounds when they can be verified, even if the tooltip hides ranges. `WeaponDamage` gives the displayed damage endpoints in `value` and `secondValue`. For a single damage value they are equal.
- `Body` gives the complete item text after the typed edits and existing text additions. The action footer is separate. The text is in native order, which D2R displays from bottom to top.

Use `replacement` and `replacementLength` as for the ground-label editor. Leave `replacementLength` at zero for any part you do not want to edit. Higher priorities run first, and equal priorities run in registration order. Each listener sees the preceding valid edit. Invalid output or a callback fault keeps the preceding text. Listeners can unregister themselves and are removed when the plugin unloads.

