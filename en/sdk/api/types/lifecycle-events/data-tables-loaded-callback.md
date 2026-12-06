---
title: Lifecycle::DataTablesLoadedCallback
description: >-
  Receives notice that D2RLoader finished loading and processing the data
  tables.
published: true
date: '2026-12-06T23:08:58.250Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:58.250Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> Lifecycle::DataTablesLoadedCallback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/data-tables-loaded-event">const DataTablesLoadedEvent*</a> event, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Called on the owning thread</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/lifecycle_events.h</span></div>

<p>D2RLoader calls the listener inline on the thread that loads the tables, including during startup. That thread owns the loaded tables.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the data-table listener.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/data-tables-loaded-event">const DataTablesLoadedEvent*</a> event<br>The completed load and its revision. The event pointer is valid only during the call.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer supplied in DataTablesLoadedListener. It may be null.</div></div>
</div>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/lifecycle-events/data-tables-loaded-listener">Lifecycle::DataTablesLoadedListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/lifecycle-events">All types of D2RLPlugin/lifecycle_events.h</a></p>

