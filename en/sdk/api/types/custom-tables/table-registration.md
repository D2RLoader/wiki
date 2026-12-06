---
title: CustomTables::TableRegistration
description: >-
  Describes a custom table and its row layout. The plugin fills this structure
  before calling registerTable.
published: true
date: '2026-12-06T23:08:37.117Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:37.117Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/custom_tables.h</span></div>

<p>D2RLoader copies the name, columns, and each column name before registerTable returns. Put Rotw resources under data/global/excel/ and Base resources under data/global/excel/base/.</p>

<p>TXT input uses tabs to separate cells and a line feed to end each line. The first line contains column names. Use printable ASCII names, list each registered column once, and do not repeat a name, even in a different case. Each data row must have the same number of cells as the header, with only printable ASCII in each cell. Do not include blank rows or rows with all cells empty. A header by itself is a valid empty table. For a registered numeric column, use an empty cell for zero or an unsigned decimal value that fits the field.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to TableRegistrationSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Registration flags. Set this field to zero in version 1.</td></tr>
<tr><td><span class="d2rl-name">name</span></td><td><span class="d2rl-type">const char*</span></td><td>The null-terminated file name stem, such as charminv, without a path or extension. Use 1 to 64 ASCII characters. Start with a lowercase letter or digit. The rest can also contain '.', '_', or '-'. D2RLoader builds the resource name as d2rloader/ &lt;plugin -id&gt;/ &lt;name &gt; before adding the extension.</td></tr>
<tr><td><span class="d2rl-name">banks</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/custom-tables/table-bank">TableBank</a></td><td>The banks to register. Set this to Base, Rotw, or All.</td></tr>
<tr><td><span class="d2rl-name">rowSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes of each compiled row. Use 1 byte to 1 MiB.</td></tr>
<tr><td><span class="d2rl-name">columns</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/custom-tables/column-definition">const ColumnDefinition*</a></td><td>The array of non-overlapping column definitions. This pointer cannot be null.</td></tr>
<tr><td><span class="d2rl-name">columnCount</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of definitions in columns. Use 1 to 349 columns.</td></tr>
<tr><td><span class="d2rl-name">columnStride</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The distance in bytes between consecutive definitions. Set this to ColumnDefinitionSize for a version 1 array. The limit is 4,096 bytes. This stride lets later SDK versions append fields without changing how version 1 arrays are read.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/custom-table/register-table">CustomTableService.registerTable</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/custom-tables">All types of D2RLPlugin/custom_tables.h</a></p>

