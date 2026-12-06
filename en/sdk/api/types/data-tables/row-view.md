---
title: DataTables::RowView
description: >-
  Describes one compiled table row. D2RLoader fills this structure on a
  successful row query.
published: true
date: '2026-12-06T23:08:37.882Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:37.882Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/data_tables.h</span></div>

<p>The row pointer follows the same ownership, lifetime, and thread rules as TableView::rows.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. Set it to RowViewSize before the lookup. D2RLoader requires at least RowViewRequiredSize and returns the number of bytes it wrote.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Row view flags. D2RLoader sets them to zero.</td></tr>
<tr><td><span class="d2rl-name">tableId</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/data-tables/table-id">TableId</a></td><td>The SDK ID of the table in which the lookup found the row.</td></tr>
<tr><td><span class="d2rl-name">bank</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/data-tables/bank">Bank</a></td><td>The game version's data bank in which the lookup found the row.</td></tr>
<tr><td><span class="d2rl-name">revision</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The load revision of the row's table. It matches the revision in DataTablesLoadedEvent for this load.</td></tr>
<tr><td><span class="d2rl-name">row</span></td><td><span class="d2rl-type">const void*</span></td><td>Borrowed, read-only pointer to the compiled row.</td></tr>
<tr><td><span class="d2rl-name">rowIndex</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The zero-based position of the row in its compiled table, even when the lookup used an ID or code.</td></tr>
<tr><td><span class="d2rl-name">rowSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of the selected row in bytes. Check it against the expected layout before casting row.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint64_t</span></td><td>Reserved. D2RLoader writes zero to the bytes of this field that fit in the supplied size.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/data-table/find-row-by-code">DataTableService.findRowByCode</a></li>
<li><a href="/en/sdk/api/services/data-table/find-row-by-id">DataTableService.findRowById</a></li>
<li><a href="/en/sdk/api/services/data-table/get-row">DataTableService.getRow</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/data-tables">All types of D2RLPlugin/data_tables.h</a></p>

