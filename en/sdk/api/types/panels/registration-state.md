---
title: Panels::RegistrationState
description: >-
  Describes the lifetime of a registration. D2RLoader reports the panel's state
  in PanelInfo.
published: true
date: '2026-12-06T23:09:11.454Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:11.454Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/panels.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Unknown</span></td><td>0</td><td>No registration state is specified. A successful getPanelInfo does not report this value.</td></tr>
<tr><td><span class="d2rl-type">Staged</span></td><td>1</td><td>The plugin registered the panel during load. D2RLoader has not yet made the registration active.</td></tr>
<tr><td><span class="d2rl-type">Active</span></td><td>2</td><td>D2RLoader made the registration active after plugin load. The panel can still be closed.</td></tr>
<tr><td><span class="d2rl-type">Closing</span></td><td>3</td><td>D2RLoader is removing the registration or closing its owner.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/panels/panel-info">Panels::PanelInfo</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/panels">All types of D2RLPlugin/panels.h</a></p>

