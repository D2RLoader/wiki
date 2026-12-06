---
title: ServiceQueryResult
description: Reports the outcome of a service query. D2RLoader returns one of these values.
published: true
date: '2026-12-06T23:09:15.468Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:15.468Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/services.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>D2RLoader supplied the requested service table.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>The context or output pointer is null, or D2RLoader caught a fault while processing the query.</td></tr>
<tr><td><span class="d2rl-type">UnknownService</span></td><td>2</td><td>This D2RLoader build does not recognize the service ID.</td></tr>
<tr><td><span class="d2rl-type">UnsupportedVersion</span></td><td>3</td><td>The service ID is known, but the requested version does not match the implemented version.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>4</td><td>D2RLoader could not obtain a table for the recognized service and version.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>5</td><td>D2RLoader could not obtain access for the plugin that made the query.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/plugin-api/query-service">PluginApi.queryService</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/services">All types of D2RLPlugin/services.h</a></p>

