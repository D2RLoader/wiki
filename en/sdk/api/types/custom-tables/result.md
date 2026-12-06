---
title: CustomTables::Result
description: Reports the outcome of a CustomTableService call.
published: true
date: '2026-12-06T23:08:36.671Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:36.671Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/custom_tables.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>D2RLoader completed the requested operation.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>An argument is missing or fails validation.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>2</td><td>The registration requests a bank mask, flags, or a column format that D2RLoader does not support.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>3</td><td>The bank failed to load, or D2RLoader encountered an internal error.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>4</td><td>A table or column name is already in use, or column fields overlap in a row.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>5</td><td>No registration matches the handle, or the registration does not include the requested bank.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>6</td><td>The plugin is no longer in its load phase, or the bank is not ready to copy.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>7</td><td>D2RLoader could not obtain access for the plugin.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>8</td><td>The table belongs to a different plugin context or load generation.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>9</td><td>Represents an expired table handle. Current service calls return NotFound for a removed registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>10</td><td>D2RLoader caught a fault during the call, for example while accessing plugin memory.</td></tr>
<tr><td><span class="d2rl-type">TooLarge</span></td><td>11</td><td>The registration exceeds a table, row, column, or stride limit, or the row size is zero.</td></tr>
<tr><td><span class="d2rl-type">StaleRevision</span></td><td>12</td><td>The ready bank has a different revision from the requested one. D2RLoader did not write any rows.</td></tr>
<tr><td><span class="d2rl-type">BufferTooSmall</span></td><td>13</td><td>The output buffer cannot hold all the rows in the requested snapshot.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/custom-table/copy-rows">CustomTableService.copyRows</a></li>
<li><a href="/en/sdk/api/services/custom-table/get-table-info">CustomTableService.getTableInfo</a></li>
<li><a href="/en/sdk/api/services/custom-table/register-table">CustomTableService.registerTable</a></li>
<li><a href="/en/sdk/api/services/custom-table/unregister-table">CustomTableService.unregisterTable</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/custom-tables">All types of D2RLPlugin/custom_tables.h</a></p>

