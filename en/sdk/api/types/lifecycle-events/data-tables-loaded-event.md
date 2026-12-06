---
title: Lifecycle::DataTablesLoadedEvent
description: >-
  Reports a completed data-table load. D2RLoader fills this structure for the
  listener. The event pointer is valid only until the listener returns.
published: true
date: '2026-12-06T23:08:58.399Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:58.399Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/lifecycle_events.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size in bytes. D2RLoader sets it to DataTablesLoadedEventSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Load event flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">revision</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The load revision. It starts at 1 and increases after each completed data-table load.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/lifecycle-events/data-tables-loaded-callback">Lifecycle::DataTablesLoadedCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/lifecycle-events">All types of D2RLPlugin/lifecycle_events.h</a></p>

