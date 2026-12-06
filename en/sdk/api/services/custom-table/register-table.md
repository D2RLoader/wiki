---
title: CustomTableService.registerTable
description: >-
  Registers a custom table for one or both data banks. This call stages the
  table and does not load any rows.
published: true
date: '2026-12-06T22:23:37.890Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:23:37.890Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/custom-tables/result">Result</a> registerTable( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/custom-tables/table-registration">const TableRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/custom-tables">TableHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Load only</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/custom_tables.h</span></div>

<p>D2RLoader copies the registration, the column definitions, and all their names before the call returns. The table becomes active after the plugin load succeeds. D2RLoader loads it when it rebuilds the data tables.</p>

<p>Put Rotw resources under data/global/excel/ and Base resources under data/global/excel/base/. Within that directory, put the table file in the d2rloader directory under a subdirectory named for the plugin ID. The table name uses 1 to 64 lowercase ASCII characters. It starts with a letter or digit and may also contain a hyphen, underscore, or period. Column names use 1 to 64 printable ASCII characters. For Ascii columns, length is the full capacity in bytes, including the terminating zero byte.</p>

<p>Separate TXT cells with tabs. The header must list each registered column exactly once. Each nonblank data row must have the same number of cells and end with a line feed. Use printable ASCII in the header and cells. Numeric cells are empty for zero or contain unsigned decimal values that fit the field. A header alone is valid.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/custom-tables/table-registration">const TableRegistration*</a> registration<br>The table definition. It must not be null. Set structSize to TableRegistrationSize. For a v1 array, set columnStride to ColumnDefinitionSize and each column's structSize to ColumnDefinitionSize.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/custom-tables">TableHandle*</a> handle<br>Receives the table handle. It must not be null. The call sets it to InvalidHandle first.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/custom-tables/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The table is staged and handle contains its handle.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The plugin is active. Register the table while the plugin loads.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>The plugin ID and table name are already registered, column names match without regard to case, or column fields overlap.</td></tr>
<tr><td><span class="d2rl-type">TooLarge</span></td><td>The row size is zero or greater than 1 MiB, there are more than 349 columns, the column stride exceeds 4,096 bytes, or the registry has 64 tables for this plugin instance or 256 tables in total.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The bank mask is not Base, Rotw, or All. This also covers nonzero flags or column reserved fields, an unknown column type, an Ascii length less than 2 bytes, or a nonzero length for Byte, Word, or Dword.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>registration, handle, the table name, the column array, or a column name is null. This also covers a name or plugin ID with an invalid format, zero columns, a registration or column structure below its required size, a stride below ColumnDefinitionRequiredSize, a column structure larger than the stride, overflow when computing a column address, or a field outside the row.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The plugin context is unknown, the plugin is neither loading nor active, or D2RLoader could not acquire access to the plugin.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader caught a C++ exception while it prepared or saved the registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call, such as a read or write through an invalid pointer.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/custom-table">All functions of CustomTableService</a></p>

