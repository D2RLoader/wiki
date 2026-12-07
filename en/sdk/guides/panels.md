---
title: Panels, Layouts, and Widgets
description: >-
  Plugin panels, stock-panel children, custom inventory grids, and controller
  routes.
published: true
date: '2026-12-07T00:57:58.177Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:58.177Z'
---

# Panels, Layouts, and Widgets

Use `PanelService` to register a named panel and open or close it. The name is local to the plugin. It must use 1 through 64 ASCII letters, digits, hyphens, or underscores, with no slash. D2RCore copies the name and returns a safe handle. The plugin never receives a raw widget pointer. The owner can inspect, open, close, toggle, or unregister the panel. D2RCore unregisters it when the plugin unloads. Run active panel operations from a UI callback. At other times they return `Busy`.

`PanelRegistration::flags` uses `PanelFlags`. `CloseOnEscape` makes Escape close the plugin panel like a stock panel. `GameplayLeftSlot` shares the left side of the screen with character stats and the Horadric Cube. Opening one panel in that space closes the current one. D2RCore owns the stock panel ids and pointers. The plugin only chooses the behavior.

`bindPlayerPageGrid` connects an `InventoryGridWidget` child to a custom player page. Set `PlayerPageGridBinding::structSize`, pass panel and page handles from the same plugin, and set `childName` to the layout child name. D2RCore copies the name and connects the grid when the panel opens. No native pointer is exposed.

While the panel is open, Ctrl+click moves an item between the normal inventory and custom page. D2RCore checks the page's item policy first. It uses D2R's normal search for free inventory space and can undo the whole move if it fails. The plugin does not receive an item pointer or quick-move callback.

`registerChildLayout` adds a plugin widget to a supported stock panel without replacing the stock JSON. Register it while the plugin loads. Set `stockPanel` to `StockPanel::PlayerInventory`, leave `reserved` at zero, and give it a local `localId`. `KeyboardMouseOnly` hides it from controller layouts. `ControllerOnly` hides it from keyboard and mouse layouts. Do not combine them. D2RCore returns a `ChildLayoutHandle`; pass it to `unregisterChildLayout` to remove the registration. Panel and child layouts share the same plugin resource path, so each needs a different `localId`.

For plugin `charm-inv` and local id `InventoryButton`, the child layout uses the logical name `charm-inv/InventoryButton`. Its HD file is:

```text
data/global/ui/layouts/charm-inv/InventoryButtonhd.json
```

An active mod can replace these files through the normal resource order. With no input flag, D2RCore adds `PlayerInventory` children to the HD original and expansion inventories, including controller versions. A controller-only child may use `data/global/ui/layouts/controller/<plugin-id>/`. Otherwise D2RCore uses the shared layout. Low-end sprites still work. Legacy non-HD inventory layouts are not supported yet. The child file must be strict JSON. Its root may be an `ImageWidget`, `ButtonWidget`, or another native widget with children. A button can open a plugin panel directly:

```json
"onClickMessage": "PanelManager:TogglePanel:charm-inv/CharmInvPanel"
```

D2RCore applies the panel layout and grid binding while it opens the panel. If the binding fails, it closes the panel. D2RCore and D2R still own the stock panel and added widgets; the plugin receives no widget pointers. Unregistering affects future layout loads. An existing widget stays until D2R reloads the panel or the game restarts.

`registerControllerRoute` adds a plugin panel as a tab of the controller UI switcher. Register it while the plugin loads, with a staged panel of the same plugin. `placement` names the stock tab that the new tab follows: `AfterParty`, `AfterQuestLog`, `AfterCharacter`, `AfterPlayerInventory`, `AfterSkillTree`, or `AfterHirelingInventory`. Pause stays the last tab. Tabs with the same placement keep the plugin load order. All plugins together can register 8 routes; the next one returns `Unavailable`. When a mod layout has no tab for the placement, the route has no tab, and D2RCore logs one warning.

With `PairWithPlayerInventory`, the plugin panel opens on the left and the stock player inventory opens on the right. With `ControllerRouteFlags::None`, the route is standalone: D2RCore opens and focuses only the plugin panel. A standalone route cannot use a panel with `GameplayLeftSlot` (`InvalidArgument`). The tab strip shows 8 tabs at a time. With more tabs, the strip moves by one tab when the selection passes its edge. LB and RB wrap through all tabs.

D2RCore builds the full logical panel name as `<plugin-id>/<local-id>`. The matching layout lives at `data/global/ui/layouts/<plugin-id>/<local-id>hd.json`, and the JSON root widget's `name` must exactly match the full logical name. For example, plugin `charm-inv` and local id `CharmInvPanel` use:

```text
Logical name: charm-inv/CharmInvPanel
Layout: data/global/ui/layouts/charm-inv/CharmInvPanelhd.json
```

Custom child widgets follow the same pattern, such as `charm-inv/InventoryGrid`. Pass that exact name when binding the widget.

