---
title: Widgets::EventKind
description: >-
  Selects which native widget event message the plugin configures with
  setWidgetEventMessage.
published: true
date: '2026-12-06T23:09:20.340Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:20.340Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/widgets.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Click</span></td><td>1</td><td>Selects the click message of a ButtonWidget or a derived widget.</td></tr>
<tr><td><span class="d2rl-type">InputChanged</span></td><td>2</td><td>Selects the text update message of an InputTextBoxWidget or a derived widget.</td></tr>
<tr><td><span class="d2rl-type">InputReturn</span></td><td>3</td><td>Selects the Return key message of an InputTextBoxWidget or a derived widget.</td></tr>
<tr><td><span class="d2rl-type">DropdownChanged</span></td><td>4</td><td>Selects the selection update message of a DropdownListWidget or a derived widget.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/widget/set-widget-event-message">WidgetService.setWidgetEventMessage</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/widgets">All types of D2RLPlugin/widgets.h</a></p>

