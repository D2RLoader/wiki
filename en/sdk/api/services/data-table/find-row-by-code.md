---
title: DataTableService.findRowByCode
description: >-
  Finds a compiled row by its four-byte code and gives a read-only view of the
  row.
published: true
date: '2026-12-06T22:24:33.512Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:24:33.512Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/data-tables/result">Result</a> findRowByCode( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/data-tables/bank">Bank</a> bank, <a class="d2rl-type" href="/en/sdk/api/types/data-tables/table-id">TableId</a> tableId, <span class="d2rl-type">uint32_t</span> code, <a class="d2rl-type" href="/en/sdk/api/types/data-tables/row-view">RowView*</a> view )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Owning thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/data_tables.h</span></div>

<p>Only Items and ItemTypes support this lookup. The lookup uses the first matching row in table order.</p>

<p>Call on the thread that loaded the tables, for example in a DataTablesLoadedEvent callback. Check rowSize against the layout of the running game before you cast row. Do not save, change, or free the row pointer. It expires when the next table load starts.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/data-tables/bank">Bank</a> bank<br>The table bank: Classic, Lod, or Rotw.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/data-tables/table-id">TableId</a> tableId<br>The stable ID of the table.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">uint32_t</span> code<br>The four bytes of the table code. Use MakeFourCC and match all four bytes, including any padding.</div></div>
<div><span class="d2rl-n">5</span><div><a class="d2rl-type" href="/en/sdk/api/types/data-tables/row-view">RowView*</a> view<br>Receives the row view. Set structSize to RowViewSize in bytes before the call.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/data-tables/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>view contains the row view, including the physical row index.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The table has no row with this code.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The table does not support code lookup, or it has more than 4,294,967,295 rows.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or view is null, bank is invalid, tableId is Unknown, or structSize is too small.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The tables are not ready, the bank is unavailable, or D2RLoader caught a C++ exception.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>D2RLoader could not confirm that the call came from the thread that loaded the tables.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The context is unknown, or the plugin is neither loading nor active.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a structured exception, for example while reading or writing view.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/data-table">All functions of DataTableService</a></p>

