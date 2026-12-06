---
title: Panels::PlayerPageGridBinding
description: >-
  Describes a binding from an InventoryGridWidget child to a registered player
  page. The plugin fills this structure during load, while both registrations
  are staged.
published: true
date: '2026-12-06T23:09:11.180Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:11.180Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/panels.h</span></div>

<p>D2RLoader applies the binding whenever the panel opens. D2RLoader still owns the panel, page, and native widget.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to PlayerPageGridBindingSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Binding options. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">panel</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/panels">RegistrationHandle</a></td><td>The handle of the panel that contains the grid. It must belong to the calling plugin.</td></tr>
<tr><td><span class="d2rl-name">page</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/inventory">Inventory::PageRegistrationHandle</a></td><td>The handle of the player page to show in the grid. It must belong to the calling plugin.</td></tr>
<tr><td><span class="d2rl-name">childName</span></td><td><span class="d2rl-type">const char*</span></td><td>The exact name of a direct InventoryGridWidget child, as a null-terminated string of 1 to 64 printable ASCII characters. D2RLoader copies the name before bindPlayerPageGrid returns.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/panel/bind-player-page-grid">PanelService.bindPlayerPageGrid</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/panels">All types of D2RLPlugin/panels.h</a></p>

