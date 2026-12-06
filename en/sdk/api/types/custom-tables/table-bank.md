---
title: CustomTables::TableBank
description: >-
  Selects the data banks of a custom table. getTableInfo and copyRows take
  exactly one bank: Base or Rotw.
published: true
date: '2026-12-06T23:08:36.823Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:36.823Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/custom_tables.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">None</span></td><td>0</td><td>Selects no bank. Do not use this value to register or query a table.</td></tr>
<tr><td><span class="d2rl-type">Base</span></td><td>1</td><td>Selects the bank used by Classic and Lord of Destruction.</td></tr>
<tr><td><span class="d2rl-type">Rotw</span></td><td>2</td><td>Selects the bank used by Reign of the Warlock.</td></tr>
<tr><td><span class="d2rl-type">All</span></td><td>3</td><td>Selects both banks. Use this value only as a registration mask.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/custom-table/copy-rows">CustomTableService.copyRows</a></li>
<li><a href="/en/sdk/api/services/custom-table/get-table-info">CustomTableService.getTableInfo</a></li>
<li><a href="/en/sdk/api/types/custom-tables/table-info">CustomTables::TableInfo</a></li>
<li><a href="/en/sdk/api/types/custom-tables/table-registration">CustomTables::TableRegistration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/custom-tables">All types of D2RLPlugin/custom_tables.h</a></p>

