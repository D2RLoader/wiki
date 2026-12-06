---
title: CustomTables::ColumnDefinition
description: >-
  Describes one column in the table layout that the plugin supplies to
  registerTable.
published: true
date: '2026-12-06T23:08:36.383Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:36.383Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/custom_tables.h</span></div>

<p>D2RLoader copies the definition and its name before registerTable returns.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to ColumnDefinitionSize. It must not exceed columnStride.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Column flags. Set this field to zero in version 1.</td></tr>
<tr><td><span class="d2rl-name">name</span></td><td><span class="d2rl-type">const char*</span></td><td>The null-terminated column name, with 1 to 64 printable ASCII characters before the terminator. D2RLoader matches names without regard to case. Capitalization alone cannot make a name unique.</td></tr>
<tr><td><span class="d2rl-name">type</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/custom-tables/column-type">ColumnType</a></td><td>The format and storage width of the field. For Ascii, length gives the width.</td></tr>
<tr><td><span class="d2rl-name">offset</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The byte offset from the start of each row. The field must fit in the row and not overlap another field.</td></tr>
<tr><td><span class="d2rl-name">length</span></td><td><span class="d2rl-type">uint32_t</span></td><td>For Ascii, the full destination capacity in bytes, including the null terminator. Use at least 2 bytes. Set this field to zero for Byte, Word, and Dword.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved. Set this field to zero in version 1.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/custom-tables/table-registration">CustomTables::TableRegistration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/custom-tables">All types of D2RLPlugin/custom_tables.h</a></p>

