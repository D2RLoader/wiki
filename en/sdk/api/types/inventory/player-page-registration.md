---
title: Inventory::PlayerPageRegistration
description: >-
  Describes the custom player page to register. The plugin fills this structure
  before calling registerPlayerPage.
published: true
date: '2026-12-06T23:08:49.636Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:49.636Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of the registration description in bytes. Set it to PlayerPageRegistrationSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Registration flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">logicalId</span></td><td><span class="d2rl-type">const char*</span></td><td>A null-terminated page ID of 1 to 63 ASCII characters. The first character must be a lowercase letter or digit. The remaining characters can also be hyphens, underscores, or periods. D2RLoader copies the ID before returning.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/inventory/register-player-page">InventoryService.registerPlayerPage</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/inventory">All types of D2RLPlugin/inventory.h</a></p>

