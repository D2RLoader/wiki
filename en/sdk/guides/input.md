---
title: Input Actions
description: Named actions and bindings in the Controls menu of D2R.
published: true
date: '2026-12-07T00:57:58.848Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:58.848Z'
---

# Input Actions

`InputService` registers named actions, not raw keyboard hooks. They appear in D2R's Controls menu and keep saved bindings while the plugin is missing. The Controls menu clears conflicts with D2R actions and other plugin actions. Plugin actions do not run while chat, a text field in a `TextEntry` plugin panel, or the binding control is active. D2RLoader calls the press and release handlers during input processing. Queue any UI or game work they need. Returning `Handled` consumes the key press. Register actions while the plugin loads. D2RLoader removes them when it unloads.

Add `PanelFlags::TextEntry` to a panel with an input text box. While that box has focus in the open panel, D2RLoader stops plugin actions and D2R hotkeys. The panel loses this state when the box loses focus or the panel closes.

For other key controls, register an `InputService` key listener while the plugin loads. It receives key down and key up before plugin actions and D2R hotkeys. Return `KeyEventResult::Block` to consume a key event. Use `HasInputServiceField` before calling the optional listener functions.

