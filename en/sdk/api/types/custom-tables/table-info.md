---
title: CustomTables::TableInfo
description: >-
  Describes one exact table bank. D2RLoader fills this structure when
  getTableInfo succeeds.
published: true
date: '2026-12-06T23:08:36.976Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:36.976Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/custom_tables.h</span></div>

<p>D2RLoader owns the rows. Use copyRows to receive a copy when the bank is Ready.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Set this to TableInfoSize in bytes before getTableInfo. D2RLoader replaces it with the number of bytes written.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The flags from the registration. D2RLoader reports zero in version 1.</td></tr>
<tr><td><span class="d2rl-name">handle</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/custom-tables">TableHandle</a></td><td>The handle that D2RLoader assigned to the registered table.</td></tr>
<tr><td><span class="d2rl-name">ownerGeneration</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The load generation of the plugin that registered the table.</td></tr>
<tr><td><span class="d2rl-name">revision</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The bank revision. Zero means no load result yet. It changes when D2RLoader publishes a snapshot or a load fails.</td></tr>
<tr><td><span class="d2rl-name">bank</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/custom-tables/table-bank">TableBank</a></td><td>The bank that D2RLoader queried. It is Base or Rotw, not All.</td></tr>
<tr><td><span class="d2rl-name">state</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/custom-tables/table-state">TableState</a></td><td>The registration or load state of the bank. Only Ready permits a row copy.</td></tr>
<tr><td><span class="d2rl-name">rowSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of bytes in one compiled row, as specified at registration.</td></tr>
<tr><td><span class="d2rl-name">rowCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of rows in the published snapshot. A failed load resets this count to zero.</td></tr>
<tr><td><span class="d2rl-name">byteCount</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The total size of the published rows in bytes. It is zero with no snapshot or with an empty snapshot.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint64_t</span></td><td>Reserved. D2RLoader writes zero if the supplied size includes this field.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/custom-table/get-table-info">CustomTableService.getTableInfo</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/custom-tables">All types of D2RLPlugin/custom_tables.h</a></p>

