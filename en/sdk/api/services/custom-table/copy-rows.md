---
title: CustomTableService.copyRows
description: >-
  Copies all compiled rows of one Ready bank into a buffer owned by the calling
  plugin.
published: true
date: '2026-12-06T22:23:34.354Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:23:34.354Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/custom-tables/result">Result</a> copyRows( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/custom-tables">TableHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/custom-tables/table-bank">TableBank</a> bank, <span class="d2rl-type">uint64_t</span> expectedRevision, <span class="d2rl-type">void*</span> output, <span class="d2rl-type">uint64_t</span> outputByteCount )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/custom_tables.h</span></div>

<p>D2RLoader owns the original rows. Use getTableInfo to read the revision and byte count before copying. If a reload publishes a different Ready revision before this call selects the rows, the call returns StaleRevision without writing to the buffer.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/custom-tables">TableHandle</a> handle<br>The table handle from registerTable.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/custom-tables/table-bank">TableBank</a> bank<br>The bank to copy. Use Base or Rotw.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">uint64_t</span> expectedRevision<br>The nonzero revision of the Ready bank from getTableInfo.</div></div>
<div><span class="d2rl-n">5</span><div><span class="d2rl-type">void*</span> output<br>Receives the compiled rows. It can be null if the Ready bank has no rows.</div></div>
<div><span class="d2rl-n">6</span><div><span class="d2rl-type">uint64_t</span> outputByteCount<br>The capacity of output in bytes. It must be at least the byteCount from getTableInfo. Zero bytes are enough for a Ready bank with no rows.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/custom-tables/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The buffer contains all rows. An empty bank does not write any bytes.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The bank has no Ready snapshot to copy and is not in the Failed state.</td></tr>
<tr><td><span class="d2rl-type">StaleRevision</span></td><td>The Ready snapshot has a different revision. The call did not write any rows.</td></tr>
<tr><td><span class="d2rl-type">BufferTooSmall</span></td><td>outputByteCount is less than the size of the selected rows in bytes.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The handle does not identify a registered table, or the table does not have this bank.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>handle is InvalidHandle, bank is not Base or Rotw, expectedRevision is zero, or output is null when the call would copy nonempty rows.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The handle belongs to a different plugin instance.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The plugin context is unknown, the plugin phase does not permit the call, or D2RLoader could not acquire access to the plugin.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The bank is in the Failed state, or D2RLoader caught a C++ exception.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call, such as when it could not write the output buffer.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/custom-table">All functions of CustomTableService</a></p>

