---
title: Panels::PanelInfo
description: >-
  Holds information about a panel registration. The plugin supplies the size and
  D2RLoader fills the structure. The panel and its handle remain owned by
  D2RLoader.
published: true
date: '2026-12-06T23:09:10.891Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:10.891Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/panels.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The available size in bytes. Set it to PanelInfoSize. D2RLoader reports the number of bytes it wrote here.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/panels/panel-flags">PanelFlags</a></td><td>The PanelFlags bits from the panel registration.</td></tr>
<tr><td><span class="d2rl-name">handle</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/panels">RegistrationHandle</a></td><td>The handle that D2RLoader assigned to this panel registration.</td></tr>
<tr><td><span class="d2rl-name">ownerGeneration</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The generation number of the plugin instance that owns this registration.</td></tr>
<tr><td><span class="d2rl-name">registrationState</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/panels/registration-state">RegistrationState</a></td><td>The stage of the registration's lifetime, separate from whether the panel is open.</td></tr>
<tr><td><span class="d2rl-name">presentationState</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/panels/presentation-state">PresentationState</a></td><td>The state of the panel widget. D2RLoader reports Closed for a staged panel.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved. D2RLoader writes zero if this field fits in the output.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/panel/get-panel-info">PanelService.getPanelInfo</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/panels">All types of D2RLPlugin/panels.h</a></p>

