---
title: WidgetService
description: The 26 functions of WidgetService, declared in D2RLPlugin/widgets.h.
published: true
date: '2026-12-07T01:00:17.077Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:23.480Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/widgets">Types of widgets.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/clear-input-text">clearInputText</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Clears the text of an input widget and its autocomplete.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/dispatch-ui-action">dispatchUiAction</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets/ui-action">const UiAction*</a> action ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Broadcasts a UI message. It has the same target, command, and text shape as a native panel message.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/find-panel">findPanel</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">const char*</span> name, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle*</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Finds a panel by its name.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/find-widget">findWidget</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> parent, <span class="d2rl-type">const char*</span> name, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle*</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Finds a widget by its name. The search covers the widgets below the parent handle.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/focus-widget">focusWidget</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Gives the keyboard focus to a widget.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/get-dropdown-selection">getDropdownSelection</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <span class="d2rl-type">uint32_t*</span> index ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Reads the zero-based state index of a DropdownListWidget.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/get-input-text">getInputText</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <span class="d2rl-type">char*</span> output, <span class="d2rl-type">uint32_t</span> outputSize, <span class="d2rl-type">uint32_t*</span> requiredSize ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Copies the UTF-8 text of an InputTextBoxWidget or a derived widget, with the trailing null byte.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/get-slider-value">getSliderValue</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <span class="d2rl-type">int32_t*</span> value ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Reads the value of a slider widget.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/get-text">getText</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <span class="d2rl-type">char*</span> output, <span class="d2rl-type">uint32_t</span> outputSize, <span class="d2rl-type">uint32_t*</span> requiredSize ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Reads the label of a TextBoxWidget. It does not read an input box.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/get-toggle-state">getToggleState</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <span class="d2rl-type">bool*</span> toggled ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Reads the state of a toggle widget.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/get-widget-rect">getWidgetRect</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/widgets/rect">Rect*</a> rect ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Reads the bounds of a widget. The coordinates are local to the parent of the widget.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/get-widget-screen-rect">getWidgetScreenRect</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/widgets/screen-rect">ScreenRect*</a> rect ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Reads the scaled bounds of a widget in native UI screen coordinates.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/get-widget-state">getWidgetState</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/widgets/state">State*</a> state ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Reports the current visibility, active state, and keyboard focus of a widget.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/release-handle">releaseHandle</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Gives one handle back. The call does not change the widget.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/set-dropdown-selection">setDropdownSelection</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <span class="d2rl-type">uint32_t</span> index ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Selects a state of a DropdownListWidget. The call does not send a UI message.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/set-dropdown-update-message">setDropdownUpdateMessage</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <span class="d2rl-type">const char*</span> target, <span class="d2rl-type">const char*</span> command ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Connects a DropdownListWidget to a UI message listener.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/set-image-sprite">setImageSprite</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <span class="d2rl-type">const char*</span> filename, <a class="d2rl-type" href="/en/sdk/api/types/widgets/rect">const Rect*</a> box ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Changes the sprite of an ImageWidget and fits it inside a box without a change of its proportions.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/set-input-text">setInputText</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <span class="d2rl-type">const char*</span> text ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Changes the text of an InputTextBoxWidget and sends its update message.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/set-slider-value">setSliderValue</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <span class="d2rl-type">int32_t</span> value ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Sets the value of a slider widget. The call does not send a UI message.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/set-text">setText</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <span class="d2rl-type">const char*</span> text ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Changes the label of a TextBoxWidget. It does not edit an input field.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/set-toggle-state">setToggleState</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <span class="d2rl-type">bool</span> toggled ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Sets the state of a toggle widget. The call does not send a UI message.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/set-tooltip-text">setTooltipText</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <span class="d2rl-type">const char*</span> text ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Changes the hover text of a FocusableWidget, such as a button.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/set-widget-enabled">setWidgetEnabled</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <span class="d2rl-type">bool</span> enabled ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Enables or disables a widget.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/set-widget-event-message">setWidgetEventMessage</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/widgets/event-kind">EventKind</a> event, <span class="d2rl-type">const char*</span> target, <span class="d2rl-type">const char*</span> command ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Sends a button click, an input change, an input Enter, or a dropdown change to a target and a command.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/set-widget-rect">setWidgetRect</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/widgets/rect">const Rect*</a> rect ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Changes the local bounds of a widget through the native layout setters of D2R.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> WidgetService.<a href="/en/sdk/api/services/widget/set-widget-visible">setWidgetVisible</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <span class="d2rl-type">bool</span> visible ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Shows or hides a widget.</p>
</div>

