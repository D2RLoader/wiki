---
title: Panels::PanelRegistration
description: Describes a panel that the plugin registers from D2RLoaderLoadPlugin.
published: true
date: '2026-12-06T23:09:11.036Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:11.036Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/panels.h</span></div>

<p>The layout root must be a Panel or a derived panel type. Its name must be exactly &lt;plugin -id&gt;/ &lt;localId &gt;. A generic Widget root is valid in a layout resource, but D2RLoader cannot open it as a panel.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to PanelRegistrationSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/panels/panel-flags">PanelFlags</a></td><td>The PanelFlags bits that control how the panel opens, closes, and handles text entry. Use None for no options.</td></tr>
<tr><td><span class="d2rl-name">localId</span></td><td><span class="d2rl-type">const char*</span></td><td>The plugin-local ID, as a null-terminated string of 1 to 64 ASCII letters, digits, hyphens, or underscores. Do not include a slash. D2RLoader copies the ID before registerPanel returns.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/panel/register-panel">PanelService.registerPanel</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/panels">All types of D2RLPlugin/panels.h</a></p>

