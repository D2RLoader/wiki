---
title: Panels::ChildLayoutRegistration
description: >-
  Describes a widget layout that the plugin registers during load. D2RLoader
  adds it as a child of the selected stock panel.
published: true
date: '2026-12-06T23:09:10.187Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:10.187Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/panels.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to ChildLayoutRegistrationSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/panels/child-layout-flags">ChildLayoutFlags</a></td><td>The input layouts that can include the child. Use None for both or select only one input layout.</td></tr>
<tr><td><span class="d2rl-name">stockPanel</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/panels/stock-panel">StockPanel</a></td><td>The parent stock panel. Use StockPanel::PlayerInventory.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">localId</span></td><td><span class="d2rl-type">const char*</span></td><td>The layout ID, with the same naming rules as PanelRegistration::localId. Do not reuse a panel or child layout ID. The child layout's root name must be &lt;plugin -id&gt;/ &lt;localId &gt;. D2RLoader copies the ID before registerChildLayout returns.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/panel/register-child-layout">PanelService.registerChildLayout</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/panels">All types of D2RLPlugin/panels.h</a></p>

