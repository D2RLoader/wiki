---
title: DataTableService
description: The 4 functions of DataTableService, declared in D2RLPlugin/data_tables.h.
published: true
date: '2026-12-07T00:59:13.637Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:23:43.345Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/data-tables">Types of data_tables.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/data-tables/result">Result</a> DataTableService.<a href="/en/sdk/api/services/data-table/find-row-by-code">findRowByCode</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/data-tables/bank">Bank</a> bank, <a class="d2rl-type" href="/en/sdk/api/types/data-tables/table-id">TableId</a> tableId, <span class="d2rl-type">uint32_t</span> code, <a class="d2rl-type" href="/en/sdk/api/types/data-tables/row-view">RowView*</a> view ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Finds a compiled row by its four-byte code and gives a read-only view of the row.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/data-tables/result">Result</a> DataTableService.<a href="/en/sdk/api/services/data-table/find-row-by-id">findRowById</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/data-tables/bank">Bank</a> bank, <a class="d2rl-type" href="/en/sdk/api/types/data-tables/table-id">TableId</a> tableId, <span class="d2rl-type">uint32_t</span> id, <a class="d2rl-type" href="/en/sdk/api/types/data-tables/row-view">RowView*</a> view ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Finds a compiled row by its ID and gives a read-only view of the row.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/data-tables/result">Result</a> DataTableService.<a href="/en/sdk/api/services/data-table/get-row">getRow</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/data-tables/bank">Bank</a> bank, <a class="d2rl-type" href="/en/sdk/api/types/data-tables/table-id">TableId</a> tableId, <span class="d2rl-type">uint32_t</span> rowIndex, <a class="d2rl-type" href="/en/sdk/api/types/data-tables/row-view">RowView*</a> view ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Gets a read-only view of one compiled row by its position in the table.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/data-tables/result">Result</a> DataTableService.<a href="/en/sdk/api/services/data-table/get-table">getTable</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/data-tables/bank">Bank</a> bank, <a class="d2rl-type" href="/en/sdk/api/types/data-tables/table-id">TableId</a> tableId, <a class="d2rl-type" href="/en/sdk/api/types/data-tables/table-view">TableView*</a> view ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Gets a read-only view of an active compiled Excel table.</p>
</div>

