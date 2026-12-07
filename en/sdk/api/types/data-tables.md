---
title: Types of data_tables.h
description: 'The types of D2RLPlugin/data_tables.h: 2 structs, 3 enums.'
published: true
date: '2026-12-07T01:37:42.096Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:37.425Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/data-tables/row-view">DataTables::RowView</a></td><td>Describes one compiled table row. D2RLoader fills this structure on a successful row query.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/data-tables/table-view">DataTables::TableView</a></td><td>Describes an active compiled table. D2RLoader fills this structure when getTable succeeds.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Enums</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/data-tables/bank">DataTables::Bank</a></td><td>Selects the game version's data table bank. The plugin supplies one bank for each query.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/data-tables/result">DataTables::Result</a></td><td>Reports the outcome of a DataTableService query. D2RLoader returns this value.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/data-tables/table-id">DataTables::TableId</a></td><td>Identifies a compiled table in the DataTableService catalog. The plugin supplies the ID for each query.</td><td>0.2.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

