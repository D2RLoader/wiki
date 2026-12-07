---
title: Types of custom_tables.h
description: 'The types of D2RLPlugin/custom_tables.h: 3 structs, 4 enums, 1 handle.'
published: true
date: '2026-12-07T01:00:50.531Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:36.224Z'
---

<h2>Structs</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/custom-tables/column-definition">CustomTables::ColumnDefinition</a></td><td>Describes one column in the table layout that the plugin supplies to registerTable.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/custom-tables/table-info">CustomTables::TableInfo</a></td><td>Describes one exact table bank. D2RLoader fills this structure when getTableInfo succeeds.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/custom-tables/table-registration">CustomTables::TableRegistration</a></td><td>Describes a custom table and its row layout. The plugin fills this structure before calling registerTable.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Enums</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/custom-tables/column-type">CustomTables::ColumnType</a></td><td>Selects the data type that D2RLoader stores for a column in each compiled row.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/custom-tables/result">CustomTables::Result</a></td><td>Reports the outcome of a CustomTableService call.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/custom-tables/table-bank">CustomTables::TableBank</a></td><td>Selects the data banks of a custom table. getTableInfo and copyRows take exactly one bank: Base or Rotw.</td><td>0.2.0</td></tr>
<tr><td><a href="/en/sdk/api/types/custom-tables/table-state">CustomTables::TableState</a></td><td>Reports the registration or load state of one bank in TableInfo.</td><td>0.2.0</td></tr>
</tbody></table>

<h2>Handles</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">CustomTables::TableHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a table that D2RLoader registered for a plugin. InvalidHandle identifies no table.</td><td>0.2.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

