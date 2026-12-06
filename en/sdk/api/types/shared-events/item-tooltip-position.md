---
title: SharedEvents::ItemTooltipPosition
description: Selects the visual position of an item tooltip addition.
published: true
date: '2026-12-06T23:09:17.680Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:17.680Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/shared_events.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Top</span></td><td>0</td><td>Insert at the top of the region. This is the zero value and requires anchor None and fallback Omit.</td></tr>
<tr><td><span class="d2rl-type">Bottom</span></td><td>1</td><td>Insert at the bottom of the region. Requires anchor None and fallback Omit.</td></tr>
<tr><td><span class="d2rl-type">AboveAnchor</span></td><td>2</td><td>Insert immediately above the named tooltip line. Requires an anchor other than None and excludes ActionFooter.</td></tr>
<tr><td><span class="d2rl-type">BelowAnchor</span></td><td>3</td><td>Insert immediately below the named tooltip line. Requires an anchor other than None and excludes ActionFooter.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/shared-events/item-tooltip-listener">SharedEvents::ItemTooltipListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/shared-events">All types of D2RLPlugin/shared_events.h</a></p>

