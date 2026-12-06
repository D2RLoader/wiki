---
title: Panels::Result
description: >-
  Reports the outcome of a PanelService call. D2RLoader returns one of these
  values.
published: true
date: '2026-12-06T23:09:11.588Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:11.588Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/panels.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>The operation completed successfully.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>A required argument is missing or an input fails validation.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>2</td><td>The descriptor requests an unsupported option, or the player page cannot use the requested grid binding.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>3</td><td>A registration limit, missing runtime state, or internal error prevented the operation.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>4</td><td>An existing registration, binding, or dependency prevents the requested operation.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>5</td><td>D2RLoader could not find the requested registration, panel widget, or grid child.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>6</td><td>The calling thread, registration state, or current UI state prevents the operation.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>7</td><td>D2RLoader could not obtain access for the plugin, or the operation requires an active owner.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>8</td><td>The panel, child layout, controller route, or page belongs to a different plugin instance.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>9</td><td>A registration or grid binding changed or disappeared during the operation.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>10</td><td>D2RLoader caught a fault during the call, for example while reading or writing plugin memory.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/panel/bind-player-page-grid">PanelService.bindPlayerPageGrid</a></li>
<li><a href="/en/sdk/api/services/panel/close-panel">PanelService.closePanel</a></li>
<li><a href="/en/sdk/api/services/panel/get-panel-info">PanelService.getPanelInfo</a></li>
<li><a href="/en/sdk/api/services/panel/open-panel">PanelService.openPanel</a></li>
<li><a href="/en/sdk/api/services/panel/register-child-layout">PanelService.registerChildLayout</a></li>
<li><a href="/en/sdk/api/services/panel/register-controller-route">PanelService.registerControllerRoute</a></li>
<li><a href="/en/sdk/api/services/panel/register-panel">PanelService.registerPanel</a></li>
<li><a href="/en/sdk/api/services/panel/toggle-panel">PanelService.togglePanel</a></li>
<li><a href="/en/sdk/api/services/panel/unregister-child-layout">PanelService.unregisterChildLayout</a></li>
<li><a href="/en/sdk/api/services/panel/unregister-controller-route">PanelService.unregisterControllerRoute</a></li>
<li><a href="/en/sdk/api/services/panel/unregister-panel">PanelService.unregisterPanel</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/panels">All types of D2RLPlugin/panels.h</a></p>

