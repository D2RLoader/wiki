---
title: CustomTableService.unregisterTable
description: >-
  Removes a custom table owned by the calling plugin. The handle no longer
  identifies a registered table.
published: true
date: '2026-12-06T22:23:38.547Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:23:38.547Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/custom-tables/result">Result</a> unregisterTable( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/custom-tables">TableHandle</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/custom_tables.h</span></div>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/custom-tables">TableHandle</a> handle<br>The table handle from registerTable.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/custom-tables/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader removed the registration.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The handle does not identify a registered table.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>handle is InvalidHandle.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The handle belongs to a different plugin instance.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The plugin context is unknown, the plugin phase does not permit the call, or D2RLoader could not acquire access to the plugin.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader caught a C++ exception while it accessed the registry.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/custom-table">All functions of CustomTableService</a></p>

