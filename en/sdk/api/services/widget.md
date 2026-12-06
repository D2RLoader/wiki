---
title: WidgetService
description: The 26 functions of WidgetService, declared in D2RLPlugin/widgets.h.
published: true
date: '2026-12-06T23:08:23.480Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:23.480Z'
---

<table class="d2rl-functions"><thead><tr><th>Function</th><th>What it does</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/clear-input-text">clearInputText</a></td><td>Clears the text of an input widget and its autocomplete.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/dispatch-ui-action">dispatchUiAction</a></td><td>Broadcasts a UI message. It has the same target, command, and text shape as a native panel message.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/find-panel">findPanel</a></td><td>Finds a panel by its name.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/find-widget">findWidget</a></td><td>Finds a widget by its name. The search covers the widgets below the parent handle.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/focus-widget">focusWidget</a></td><td>Gives the keyboard focus to a widget.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/get-dropdown-selection">getDropdownSelection</a></td><td>Reads the zero-based state index of a DropdownListWidget.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/get-input-text">getInputText</a></td><td>Copies the UTF-8 text of an InputTextBoxWidget or a derived widget, with the trailing null byte.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/get-slider-value">getSliderValue</a></td><td>Reads the value of a slider widget.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/get-text">getText</a></td><td>Reads the label of a TextBoxWidget. It does not read an input box.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/get-toggle-state">getToggleState</a></td><td>Reads the state of a toggle widget.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/get-widget-rect">getWidgetRect</a></td><td>Reads the bounds of a widget. The coordinates are local to the parent of the widget.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/get-widget-screen-rect">getWidgetScreenRect</a></td><td>Reads the scaled bounds of a widget in native UI screen coordinates.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/get-widget-state">getWidgetState</a></td><td>Reports the current visibility, active state, and keyboard focus of a widget.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/release-handle">releaseHandle</a></td><td>Gives one handle back. The call does not change the widget.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/set-dropdown-selection">setDropdownSelection</a></td><td>Selects a state of a DropdownListWidget. The call does not send a UI message.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/set-dropdown-update-message">setDropdownUpdateMessage</a></td><td>Connects a DropdownListWidget to a UI message listener.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/set-image-sprite">setImageSprite</a></td><td>Changes the sprite of an ImageWidget and fits it inside a box without a change of its proportions.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/set-input-text">setInputText</a></td><td>Changes the text of an InputTextBoxWidget and sends its update message.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/set-slider-value">setSliderValue</a></td><td>Sets the value of a slider widget. The call does not send a UI message.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/set-text">setText</a></td><td>Changes the label of a TextBoxWidget. It does not edit an input field.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/set-toggle-state">setToggleState</a></td><td>Sets the state of a toggle widget. The call does not send a UI message.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/set-tooltip-text">setTooltipText</a></td><td>Changes the hover text of a FocusableWidget, such as a button.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/set-widget-enabled">setWidgetEnabled</a></td><td>Enables or disables a widget.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/set-widget-event-message">setWidgetEventMessage</a></td><td>Sends a button click, an input change, an input Enter, or a dropdown change to a target and a command.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/set-widget-rect">setWidgetRect</a></td><td>Changes the local bounds of a widget through the native layout setters of D2R.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/widget/set-widget-visible">setWidgetVisible</a></td><td>Shows or hides a widget.</td><td>0.2.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/widgets">The types of D2RLPlugin/widgets.h</a></p>

