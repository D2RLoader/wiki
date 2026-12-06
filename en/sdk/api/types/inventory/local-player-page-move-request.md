---
title: Inventory::LocalPlayerPageMoveRequest
description: >-
  Describes one move between the cursor and a custom player page. The plugin
  fills this structure.
published: true
date: '2026-12-06T23:08:48.215Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:48.215Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of the move request in bytes. Set it to LocalPlayerPageMoveRequestSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Move flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">kind</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/inventory/local-player-page-move-kind">LocalPlayerPageMoveKind</a></td><td>The direction of the transfer. Set this field to CursorToPage or PageToCursor.</td></tr>
<tr><td><span class="d2rl-name">x</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The zero-based column of the cell in the custom page grid. It must be less than the grid width.</td></tr>
<tr><td><span class="d2rl-name">y</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The zero-based row of the cell in the custom page grid. It must be less than the grid height.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/inventory/execute-local-player-move">InventoryService.executeLocalPlayerMove</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/inventory">All types of D2RLPlugin/inventory.h</a></p>

