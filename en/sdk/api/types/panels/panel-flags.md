---
title: Panels::PanelFlags
description: >-
  Selects optional panel behavior. The plugin sets these bits in
  PanelRegistration.
published: true
date: '2026-12-06T23:09:10.757Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:10.757Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/panels.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">None</span></td><td>0</td><td>Uses no optional panel behavior.</td></tr>
<tr><td><span class="d2rl-type">CloseOnEscape</span></td><td>1</td><td>Lets an unhandled Escape key press close an open panel.</td></tr>
<tr><td><span class="d2rl-type">GameplayLeftSlot</span></td><td>2</td><td>Puts the plugin panel on the left and the stock player inventory on the right during gameplay. Opening the panel closes incompatible stock compositions as the native UI switcher does. When the panel closes, D2RLoader closes the inventory if it opened it for the panel. Otherwise the inventory stays open.</td></tr>
<tr><td><span class="d2rl-type">TextEntry</span></td><td>4</td><td>Suppresses plugin actions and D2R hotkeys while an input text box in this open panel has focus. <span class="d2rl-since">Since SDK 0.4.0</span></td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/panels/panel-info">Panels::PanelInfo</a></li>
<li><a href="/en/sdk/api/types/panels/panel-registration">Panels::PanelRegistration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/panels">All types of D2RLPlugin/panels.h</a></p>

