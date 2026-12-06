---
title: Lifecycle::DataTablesLoadedListener
description: >-
  Describes a listener for completed data-table loads. The plugin fills it and
  registers it during D2RLoaderLoadPlugin.
published: true
date: '2026-12-06T23:08:58.535Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:58.535Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/lifecycle_events.h</span></div>

<p>D2RLoader calls listeners in registration order on the thread that loads the tables. It calls them inline after it loads stock and plugin tables and finishes processing those tables. Keep each callback short. A plugin can register more than one listener. D2RLoader removes them all when the plugin unloads.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. Set it to DataTablesLoadedListenerSize. It must be at least DataTablesLoadedListenerRequiredSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Listener flags. Set this field to zero for a data-table notification.</td></tr>
<tr><td><span class="d2rl-name">callback</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/data-tables-loaded-callback">DataTablesLoadedCallback</a></td><td>The function to call after a completed data-table load. It cannot be null.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>The plugin pointer to pass to the data-table callback. It may be null.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/lifecycle/register-data-tables-loaded-listener">LifecycleService.registerDataTablesLoadedListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/lifecycle-events">All types of D2RLPlugin/lifecycle_events.h</a></p>

