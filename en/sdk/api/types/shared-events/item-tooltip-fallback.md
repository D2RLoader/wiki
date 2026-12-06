---
title: SharedEvents::ItemTooltipFallback
description: >-
  Selects what to do with a tooltip addition if D2RLoader cannot find the named
  anchor line.
published: true
date: '2026-12-06T23:09:17.396Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:17.396Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/shared_events.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Omit</span></td><td>0</td><td>Do not show the addition if the anchor is missing. Use this zero value for Top or Bottom as well.</td></tr>
<tr><td><span class="d2rl-type">RegionTop</span></td><td>1</td><td>Show the addition at the top of the selected region.</td></tr>
<tr><td><span class="d2rl-type">RegionBottom</span></td><td>2</td><td>Show the addition at the bottom of the selected region.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/shared-events/item-tooltip-listener">SharedEvents::ItemTooltipListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/shared-events">All types of D2RLPlugin/shared_events.h</a></p>

