---
title: DataTables::TableView
description: >-
  Describes an active compiled table. D2RLoader fills this structure when
  getTable succeeds.
published: true
date: '2026-12-06T23:08:38.196Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:38.196Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/data_tables.h</span></div>

<p>Use rows only on the thread that finished loading the tables. Do not change or free the data. Stop using rows when the tables unload or the next table load starts.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. Set it to TableViewSize before calling getTable. D2RLoader requires at least TableViewRequiredSize and returns the number of bytes it wrote.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>View flags. D2RLoader sets them to zero.</td></tr>
<tr><td><span class="d2rl-name">tableId</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/data-tables/table-id">TableId</a></td><td>The SDK table ID supplied to getTable.</td></tr>
<tr><td><span class="d2rl-name">bank</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/data-tables/bank">Bank</a></td><td>The game version's data bank selected by getTable's bank argument.</td></tr>
<tr><td><span class="d2rl-name">revision</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The load revision. This value matches the revision in DataTablesLoadedEvent for this load.</td></tr>
<tr><td><span class="d2rl-name">rows</span></td><td><span class="d2rl-type">const void*</span></td><td>Borrowed pointer to the contiguous array of compiled rows. An empty table can have a null pointer.</td></tr>
<tr><td><span class="d2rl-name">rowCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of compiled rows in the array. Zero means the table is empty.</td></tr>
<tr><td><span class="d2rl-name">rowSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of each row in bytes. Check it against the expected layout before casting rows.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint64_t</span></td><td>Reserved. D2RLoader writes zero to the bytes of this field that fit in the supplied size.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/data-table/get-table">DataTableService.getTable</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/data-tables">All types of D2RLPlugin/data_tables.h</a></p>

