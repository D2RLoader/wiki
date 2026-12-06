---
title: CustomTables::TableState
description: Reports the registration or load state of one bank in TableInfo.
published: true
date: '2026-12-06T23:08:37.291Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:37.291Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/custom_tables.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Unknown</span></td><td>0</td><td>The initial state of a bank that the registration did not select.</td></tr>
<tr><td><span class="d2rl-type">Staged</span></td><td>1</td><td>The plugin registered the bank, but D2RLoader has not committed the registration.</td></tr>
<tr><td><span class="d2rl-type">Active</span></td><td>2</td><td>D2RLoader committed the registration, but has not started loading the bank.</td></tr>
<tr><td><span class="d2rl-type">Loading</span></td><td>3</td><td>A load or reload is in progress. The rows are not available to copy.</td></tr>
<tr><td><span class="d2rl-type">Ready</span></td><td>4</td><td>D2RLoader published a snapshot. Its rows can be copied with the matching revision.</td></tr>
<tr><td><span class="d2rl-type">Failed</span></td><td>5</td><td>The latest load failed. D2RLoader discarded any previous rows in this bank.</td></tr>
<tr><td><span class="d2rl-type">Closing</span></td><td>6</td><td>The owning plugin is closing. The rows are no longer available to copy.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/custom-tables/table-info">CustomTables::TableInfo</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/custom-tables">All types of D2RLPlugin/custom_tables.h</a></p>

