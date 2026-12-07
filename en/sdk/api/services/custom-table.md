---
title: CustomTableService
description: The 4 functions of CustomTableService, declared in D2RLPlugin/custom_tables.h.
published: true
date: '2026-12-07T01:37:10.652Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:23:33.280Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/custom-tables">Types of custom_tables.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/custom-tables/result">Result</a> CustomTableService.<a href="/en/sdk/api/services/custom-table/copy-rows">copyRows</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/custom-tables">TableHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/custom-tables/table-bank">TableBank</a> bank, <span class="d2rl-type">uint64_t</span> expectedRevision, <span class="d2rl-type">void*</span> output, <span class="d2rl-type">uint64_t</span> outputByteCount ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Copies all compiled rows of one Ready bank into a buffer owned by the calling plugin.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/custom-tables/result">Result</a> CustomTableService.<a href="/en/sdk/api/services/custom-table/get-table-info">getTableInfo</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/custom-tables">TableHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/custom-tables/table-bank">TableBank</a> bank, <a class="d2rl-type" href="/en/sdk/api/types/custom-tables/table-info">TableInfo*</a> info ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Reads the state, revision, row size, row count, and byte count of one bank owned by the calling plugin.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/custom-tables/result">Result</a> CustomTableService.<a href="/en/sdk/api/services/custom-table/register-table">registerTable</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/custom-tables/table-registration">const TableRegistration*</a> registration, <a class="d2rl-type" href="/en/sdk/api/types/custom-tables">TableHandle*</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Registers a custom table for one or both data banks. This call stages the table and does not load any rows.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/custom-tables/result">Result</a> CustomTableService.<a href="/en/sdk/api/services/custom-table/unregister-table">unregisterTable</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/custom-tables">TableHandle</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Removes a custom table owned by the calling plugin. The handle no longer identifies a registered table.</p>
</div>

