---
title: Inventory::PageRegistrationState
description: >-
  Describes the state of a page registration, separate from whether its grid is
  configured.
published: true
date: '2026-12-06T23:08:48.656Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:48.656Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Unknown</span></td><td>0</td><td>No registration state is specified.</td></tr>
<tr><td><span class="d2rl-type">Staged</span></td><td>1</td><td>The plugin registered the page during load. The registration waits for that load to commit.</td></tr>
<tr><td><span class="d2rl-type">Active</span></td><td>2</td><td>D2RLoader has activated the registration. The grid can still require configuration.</td></tr>
<tr><td><span class="d2rl-type">Closing</span></td><td>3</td><td>D2RLoader has begun to close the registration during plugin cleanup.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/inventory/page-registration-info">Inventory::PageRegistrationInfo</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/inventory">All types of D2RLPlugin/inventory.h</a></p>

