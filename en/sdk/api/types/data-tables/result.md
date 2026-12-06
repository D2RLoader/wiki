---
title: DataTables::Result
description: Reports the outcome of a DataTableService query. D2RLoader returns this value.
published: true
date: '2026-12-06T23:08:37.735Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:37.735Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/data_tables.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>D2RLoader wrote the requested view.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>An argument is missing or fails validation.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>2</td><td>D2RLoader cannot provide the requested table or lookup.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>3</td><td>The tables are not ready, the bank is unavailable, or D2RLoader caught a C++ exception.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>4</td><td>DataTableService does not report conflicts.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>5</td><td>The lookup did not find a readable row.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>6</td><td>D2RLoader could not confirm that the query came from the thread that finished loading the tables.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>7</td><td>The context is unknown or the plugin is neither loading nor active.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>8</td><td>DataTableService does not report ownership mismatches.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>9</td><td>DataTableService does not use row or table handles.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>10</td><td>D2RLoader caught a structured exception during the query.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/data-table/find-row-by-code">DataTableService.findRowByCode</a></li>
<li><a href="/en/sdk/api/services/data-table/find-row-by-id">DataTableService.findRowById</a></li>
<li><a href="/en/sdk/api/services/data-table/get-row">DataTableService.getRow</a></li>
<li><a href="/en/sdk/api/services/data-table/get-table">DataTableService.getTable</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/data-tables">All types of D2RLPlugin/data_tables.h</a></p>

