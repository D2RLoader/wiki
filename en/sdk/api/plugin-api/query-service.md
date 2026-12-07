---
title: PluginApi.queryService
description: Gets a D2RLoader service table by ID and exact ABI version.
published: true
date: '2026-12-07T01:37:08.235Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:22:46.571Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/services/service-query-result">ServiceQueryResult</a> queryService( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/services/service-id">ServiceId</a> serviceId, <span class="d2rl-type">uint32_t</span> serviceVersion, <span class="d2rl-type">const void**</span> service )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>API v0.2.0</span><span>D2RLPlugin/context.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasPluginApiField(api, PluginApiQueryServiceSize)</code> is true.</p>

<p>D2RLoader owns the table. Do not change or free it. Check the table size before using fields that may be absent. A query can also succeed during plugin cleanup. Each function in the table has its own call rules.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/services/service-id">ServiceId</a> serviceId<br>The requested service ID.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">uint32_t</span> serviceVersion<br>The requested service ABI version. It must match exactly.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">const void**</span> service<br>Receives the table pointer. It must be writable and must not be null. D2RLoader clears it before checking the plugin, service ID, or version.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/services/service-query-result">ServiceQueryResult</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>service receives the table pointer.</td></tr>
<tr><td><span class="d2rl-type">UnknownService</span></td><td>D2RLoader does not recognize serviceId.</td></tr>
<tr><td><span class="d2rl-type">UnsupportedVersion</span></td><td>D2RLoader knows the service, but serviceVersion does not match its ABI version.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The service does not provide a table in the current runtime mode.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader cannot obtain access to the plugin. It must be loading, active, faulted, or closing.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or service is null, service is not writable, or D2RLoader caught a fault.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/plugin-api">All functions of PluginApi</a></p>

