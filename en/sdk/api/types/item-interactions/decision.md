---
title: ItemInteractions::Decision
description: Tells D2RLoader what to do after the plugin handles an item activation.
published: true
date: '2026-12-06T23:08:56.026Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:56.026Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item_interactions.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Continue</span></td><td>0</td><td>Let later matching listeners run. Normal handling proceeds if none consume the event.</td></tr>
<tr><td><span class="d2rl-type">Consume</span></td><td>1</td><td>Stop later listeners and skip normal handling of this activation.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/item-interactions/item-interaction-callback">ItemInteractions::ItemInteractionCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item-interactions">All types of D2RLPlugin/item_interactions.h</a></p>

