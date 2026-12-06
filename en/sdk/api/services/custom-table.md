---
title: CustomTableService
description: The 4 functions of CustomTableService, declared in D2RLPlugin/custom_tables.h.
published: true
date: '2026-12-06T22:23:33.280Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:23:33.280Z'
---

<table class="d2rl-functions"><thead><tr><th>Function</th><th>What it does</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/custom-table/copy-rows">copyRows</a></td><td>Copies all compiled rows of one Ready bank into a buffer owned by the calling plugin.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/custom-table/get-table-info">getTableInfo</a></td><td>Reads the state, revision, row size, row count, and byte count of one bank owned by the calling plugin.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/custom-table/register-table">registerTable</a></td><td>Registers a custom table for one or both data banks. This call stages the table and does not load any rows.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/custom-table/unregister-table">unregisterTable</a></td><td>Removes a custom table owned by the calling plugin. The handle no longer identifies a registered table.</td><td>0.2.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/custom-tables">The types of D2RLPlugin/custom_tables.h</a></p>

