---
title: Items::SeedMode
description: Selects where D2RLoader obtains the seeds for item creation.
published: true
date: '2026-12-06T23:08:54.746Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:54.746Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Random</span></td><td>0</td><td>Uses game-generated seeds. Set both seed fields to zero.</td></tr>
<tr><td><span class="d2rl-type">Deterministic</span></td><td>1</td><td>Uses the supplied generationSeed and itemSeed. D2RLoader checks both values on the resulting item.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/item/item-create-spec">Items::ItemCreateSpec</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

