---
title: Inventory::PageRegistrationInfo
description: >-
  Holds the details that D2RLoader returns from getRegistrationInfo. The plugin
  supplies the output buffer.
published: true
date: '2026-12-06T23:08:48.512Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:48.512Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Set this field to the buffer size in bytes, at least PageRegistrationInfoRequiredSize. On success, D2RLoader replaces it with the number of bytes written.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The flags from the page registration. D2RLoader currently accepts only zero.</td></tr>
<tr><td><span class="d2rl-name">handle</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/inventory">PageRegistrationHandle</a></td><td>The handle returned when the plugin registered this page.</td></tr>
<tr><td><span class="d2rl-name">ownerGeneration</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The load generation of the plugin that owns the page.</td></tr>
<tr><td><span class="d2rl-name">state</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/inventory/page-registration-state">PageRegistrationState</a></td><td>The state of the page registration, independent of the grid configuration.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. D2RLoader writes zero if the buffer includes this field.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/inventory/get-registration-info">InventoryService.getRegistrationInfo</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/inventory">All types of D2RLPlugin/inventory.h</a></p>

