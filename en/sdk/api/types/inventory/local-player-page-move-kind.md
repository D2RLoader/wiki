---
title: Inventory::LocalPlayerPageMoveKind
description: >-
  Selects the direction of an item move between the cursor and a custom player
  page.
published: true
date: '2026-12-06T23:08:48.057Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:48.057Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Unknown</span></td><td>0</td><td>No direction is selected. executeLocalPlayerMove rejects this value.</td></tr>
<tr><td><span class="d2rl-type">CursorToPage</span></td><td>1</td><td>Place the cursor item with its top-left corner at the requested cell.</td></tr>
<tr><td><span class="d2rl-type">PageToCursor</span></td><td>2</td><td>Pick up the item that occupies the requested cell. The cell need not be its top-left cell.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/inventory/local-player-page-move-request">Inventory::LocalPlayerPageMoveRequest</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/inventory">All types of D2RLPlugin/inventory.h</a></p>

