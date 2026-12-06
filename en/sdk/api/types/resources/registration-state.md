---
title: Resources::RegistrationState
description: >-
  Describes the lifetime of a resource registration. D2RLoader reports the state
  in RegistrationInfo.
published: true
date: '2026-12-06T23:09:14.042Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:14.042Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/resources.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Unknown</span></td><td>0</td><td>No registration state is specified. A successful getRegistrationInfo does not report this value.</td></tr>
<tr><td><span class="d2rl-type">Staged</span></td><td>1</td><td>The resource is registered but is not available for file lookup until D2RLoader activates its owner's resources. A registration during the plugin load is staged until the load succeeds. A later registration is active at once.</td></tr>
<tr><td><span class="d2rl-type">Active</span></td><td>2</td><td>D2RLoader activated the registration. File lookups can now use it.</td></tr>
<tr><td><span class="d2rl-type">Closing</span></td><td>3</td><td>D2RLoader is closing the owner. File lookups cannot select this registration.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/resources/registration-info">Resources::RegistrationInfo</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/resources">All types of D2RLPlugin/resources.h</a></p>

