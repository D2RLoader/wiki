---
title: Panels::ControllerRouteRegistration
description: Describes a controller UI switcher tab that the plugin registers during load.
published: true
date: '2026-12-06T23:09:10.611Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:10.611Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/panels.h</span></div>

<p>All plugins together can register at most eight routes.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to ControllerRouteRegistrationSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/panels/controller-route-flags">ControllerRouteFlags</a></td><td>The controller panel display to use. Select None for a standalone panel or PairWithPlayerInventory for the paired display.</td></tr>
<tr><td><span class="d2rl-name">panel</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/panels">RegistrationHandle</a></td><td>The handle of the panel to open. It must belong to the calling plugin and still be staged.</td></tr>
<tr><td><span class="d2rl-name">placement</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/panels/controller-route-placement">ControllerRoutePlacement</a></td><td>The stock tab that this route follows. Routes at the same placement keep their registration order during plugin load. If a mod layout omits that stock tab, the route has no tab.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">localizedLabelKey</span></td><td><span class="d2rl-type">const char*</span></td><td>The null-terminated localization key used for the label. Start with an at sign and include at least one character after it. Use at most 255 printable ASCII characters, including the at sign, with no spaces. D2RLoader copies the key during the call. A key without a namespace uses the namespace of the calling plugin.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/panel/register-controller-route">PanelService.registerControllerRoute</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/panels">All types of D2RLPlugin/panels.h</a></p>

