---
title: Existing Widgets
description: Find and control existing UI widgets, and use native dropdowns.
published: true
date: '2026-12-07T00:57:59.454Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:59.454Z'
---

# Existing Widgets

`WidgetService` finds existing panels and child widgets by name. Its handles store plugin-owned paths, not game pointers, so they still work after a panel is reopened. From a UI callback, a plugin may read a local rectangle, change visibility or enabled state, and send a normal target/command/text action. `getInputText` accepts an `InputTextBoxWidget` or a derived widget. Call it first with a null or small output buffer to get `BufferTooSmall` and the required UTF-8 byte count. The count includes the trailing null byte. Call it again with a large enough buffer. Like the other widget calls, it must run on the UI thread.

Each different path takes one handle. For example, a panel, a row in it, and a label in that row take three handles. A second lookup of the same path returns the same handle, so a plugin can look up a widget again at any time. A plugin can hold 16,384 handles at one time (256 before D2RLoader 1.4.0). At the limit, `findPanel` and `findWidget` return `Unavailable` for a new path.

`releaseHandle` gives one handle back when the plugin does not need it any more. It does not change the widget. After the call, the handle returns `StaleHandle`, and a later lookup of the same path returns a new handle. Handles that the plugin found through the released handle continue to work. For example, release the handles of list rows that the plugin does not show any more. Check `WidgetServiceReleaseHandleFieldEnd` with `HasWidgetServiceField` before calling this optional function. D2RLoader releases all handles of a plugin when the plugin unloads.

`setText` changes a text label and accepts up to 4,095 UTF-8 bytes. `getText` reads a label. `setInputText` writes an input box and sends its text change message. It accepts up to 4,095 UTF-8 bytes and checks the box's length limit. `clearInputText` also clears autocomplete. `focusWidget` puts keyboard focus on a visible, active control in an open panel. For example, call `clearInputText` after a successful send, then call `focusWidget` when the panel opens. `getWidgetState` reads visibility, enabled state, and focus. `setWidgetRect` changes local position and size through D2R's layout functions.

`getWidgetScreenRect` reads the widget's screen position and scaled size. It includes parent positions, anchors, and UI scaling. Hidden widgets can also be measured. Compare two widgets with this function. Do not mix these values with local rectangles or overlay canvas coordinates.

For example, show a wider left panel only when its right edge stays left of the inventory's left edge. Keep space between the frames. Check `WidgetServiceGetWidgetScreenRectFieldEnd` with `HasWidgetServiceField` before calling this optional function.

Dropdowns, toggle buttons, and sliders have typed get and set calls. Dropdown indices start at zero. A slider value must be between its minimum and maximum. These setters do not send a UI message.

`setWidgetEventMessage` binds a button click, input change, input Enter, or dropdown change to a target and command. Call it after each panel open. Omit the matching message field from the layout. A UI message listener receives the custom target before D2R handles the message. Consume a plugin message after handling it. For dropdowns, see [Native dropdowns](#native-dropdowns).

`setTooltipText` changes the hover text of a focusable widget, such as a button. It accepts up to 16,383 UTF-8 bytes. For buttons, it updates both enabled and disabled hover text. Empty text clears it. `setImageSprite` loads a game UI sprite into an `ImageWidget`. It keeps the image's proportions and centers it inside a rectangle in parent coordinates. For example, a 98 × 98 rune image stays centered in a 128 × 128 card icon. Pass a logical path without `.sprite`, such as `items\\misc\\rune\\ber_rune`. Check each optional field with `HasWidgetServiceField` before use. Call these functions on the UI thread.

## Native dropdowns

Use `"type": "DropdownListWidget"` and list the option labels in the widget's `fields.states` array. D2R reads and renders these options when it loads your plugin layout. The first option is index `0`. For example, with states `["All", "Unique"]`, `getDropdownSelection` returns `1` for `"Unique"`. Call `setDropdownSelection` on the UI thread after opening the panel to set the initial selection. It changes the visible option without sending a change event.

To handle user changes, omit `onUpdateMessage` from the layout and register a UI message listener with `SharedEventService`. After each panel open, find the dropdown by name and call `setWidgetEventMessage` with `Widgets::EventKind::DropdownChanged`. Give it a target and command unique to your plugin. Each name must be nonempty, null-terminated, and at most 127 bytes. The runtime binding lets you use names the layout parser does not know.

In the listener, match the target and command and call `getDropdownSelection`. The dropdown sends the index as binary data, so `UiMessageEvent::text` is null. Return `UiMessageAction::Consume` for your message. To preserve the selection when reopening the panel, store the index and apply it again before rebinding.

These calls are available in D2RLoader 1.4.0. Query `WidgetService` version 1 with `context->QueryService(&widgets)`. A version match does not guarantee that the service table includes these fields. Check `HasWidgetServiceField` with the field end for each function you use, then check its pointer for null:

- `getDropdownSelection`: `WidgetServiceDropdownSelectionFieldEnd`.
- `setDropdownSelection`: `WidgetServiceSetDropdownSelectionFieldEnd`.
- `setWidgetEventMessage`: `WidgetServiceSetWidgetEventMessageFieldEnd`.
- `setDropdownUpdateMessage`: `WidgetServiceSetDropdownUpdateMessageFieldEnd`. This dropdown-specific function binds the same event and can be used when the generic binding is unavailable.

One size check for the last field you use also covers the preceding fields. The [dropdown sample](https://github.com/D2RLoader/PluginSDK/blob/master/examples/README.md#native-dropdown-plugin) shows the layout, service checks, change listener, and reopening logic together.

