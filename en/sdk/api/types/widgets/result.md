---
title: Widgets::Result
description: >-
  Reports the outcome of a WidgetService call. D2RLoader returns one of these
  values.
published: true
date: '2026-12-06T23:09:20.649Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:20.649Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/widgets.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>The operation completed successfully.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>An argument is missing, invalid, or outside the range accepted by the call.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>2</td><td>The widget type, path depth, or requested options are not supported by the call.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>3</td><td>D2RLoader could not obtain required data or complete the operation, for example at the handle limit.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>4</td><td>D2RLoader could not find an object required by the operation, such as a widget or sprite.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>5</td><td>The call did not come from the UI thread, or the current widget state prevents it.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>6</td><td>The plugin is not active or D2RLoader could not obtain access for it.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>7</td><td>The handle belongs to a different plugin instance.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>8</td><td>The handle no longer has a table entry, or its path does not currently resolve to a widget.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>9</td><td>D2RLoader caught a fault during the call, for example while reading or writing plugin memory.</td></tr>
<tr><td><span class="d2rl-type">BufferTooSmall</span></td><td>10</td><td>The text output buffer is null or too small. The required byte count includes the trailing null byte. <span class="d2rl-since">Since SDK 0.3.0</span></td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/widget/clear-input-text">WidgetService.clearInputText</a></li>
<li><a href="/en/sdk/api/services/widget/dispatch-ui-action">WidgetService.dispatchUiAction</a></li>
<li><a href="/en/sdk/api/services/widget/find-panel">WidgetService.findPanel</a></li>
<li><a href="/en/sdk/api/services/widget/find-widget">WidgetService.findWidget</a></li>
<li><a href="/en/sdk/api/services/widget/focus-widget">WidgetService.focusWidget</a></li>
<li><a href="/en/sdk/api/services/widget/get-dropdown-selection">WidgetService.getDropdownSelection</a></li>
<li><a href="/en/sdk/api/services/widget/get-input-text">WidgetService.getInputText</a></li>
<li><a href="/en/sdk/api/services/widget/get-slider-value">WidgetService.getSliderValue</a></li>
<li><a href="/en/sdk/api/services/widget/get-text">WidgetService.getText</a></li>
<li><a href="/en/sdk/api/services/widget/get-toggle-state">WidgetService.getToggleState</a></li>
<li><a href="/en/sdk/api/services/widget/get-widget-rect">WidgetService.getWidgetRect</a></li>
<li><a href="/en/sdk/api/services/widget/get-widget-screen-rect">WidgetService.getWidgetScreenRect</a></li>
<li><a href="/en/sdk/api/services/widget/get-widget-state">WidgetService.getWidgetState</a></li>
<li><a href="/en/sdk/api/services/widget/release-handle">WidgetService.releaseHandle</a></li>
<li><a href="/en/sdk/api/services/widget/set-dropdown-selection">WidgetService.setDropdownSelection</a></li>
<li><a href="/en/sdk/api/services/widget/set-dropdown-update-message">WidgetService.setDropdownUpdateMessage</a></li>
<li><a href="/en/sdk/api/services/widget/set-image-sprite">WidgetService.setImageSprite</a></li>
<li><a href="/en/sdk/api/services/widget/set-input-text">WidgetService.setInputText</a></li>
<li><a href="/en/sdk/api/services/widget/set-slider-value">WidgetService.setSliderValue</a></li>
<li><a href="/en/sdk/api/services/widget/set-text">WidgetService.setText</a></li>
<li><a href="/en/sdk/api/services/widget/set-toggle-state">WidgetService.setToggleState</a></li>
<li><a href="/en/sdk/api/services/widget/set-tooltip-text">WidgetService.setTooltipText</a></li>
<li><a href="/en/sdk/api/services/widget/set-widget-enabled">WidgetService.setWidgetEnabled</a></li>
<li><a href="/en/sdk/api/services/widget/set-widget-event-message">WidgetService.setWidgetEventMessage</a></li>
<li><a href="/en/sdk/api/services/widget/set-widget-rect">WidgetService.setWidgetRect</a></li>
<li><a href="/en/sdk/api/services/widget/set-widget-visible">WidgetService.setWidgetVisible</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/widgets">All types of D2RLPlugin/widgets.h</a></p>

