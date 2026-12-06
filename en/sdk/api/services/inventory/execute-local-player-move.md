---
title: InventoryService.executeLocalPlayerMove
description: >-
  Moves an item between the cursor and a custom page of the local player on the
  game host.
published: true
date: '2026-12-06T23:08:06.347Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:06.347Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> executeLocalPlayerMove( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/inventory">PageRegistrationHandle</a> handle, <a class="d2rl-type" href="/en/sdk/api/types/inventory/local-player-page-move-request">const LocalPlayerPageMoveRequest*</a> request )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Game thread</span><span>After load</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<p>Call synchronously from a game-thread callback in a local or hosted game. D2RLoader does not check the calling thread, and its lock does not protect the inventory from other game code. A TCP/IP client must use the panel binding to send the move to the host. The loader finds the player on each call and handles native item sizes without exposing pointers. CursorToPage can put one overlapping item on the cursor as part of the move.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory">PageRegistrationHandle</a> handle<br>The active, configured page registration.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/local-player-page-move-request">const LocalPlayerPageMoveRequest*</a> request<br>Non-null move request. Set structSize to LocalPlayerPageMoveRequestSize and flags to zero. x and y are zero-based cell coordinates. For CursorToPage they give the item's new top-left cell. For PageToCursor they can name any occupied cell of the item.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The loader moved the item and updated the inventory.</td></tr>
<tr><td><span class="d2rl-type">PolicyRejected</span></td><td>The page policy denied placement, or the item would violate a carry-one rule.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>The cursor is occupied on a take, or the placement is blocked or cannot fit. A cursor state that does not permit placement can also cause this result.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The page registration or source item does not exist.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The registration is not active, another move holds the transaction lock, or the page changed before the move.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The game is not local or hosted, flags is not zero, or the page, player, grid, or item state does not support this move.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>handle is InvalidHandle, request is null, structSize is too small, the move kind is invalid, the coordinates are outside the page, or the item used to evaluate the policy is invalid.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The registration belongs to a different plugin or load generation.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The plugin is not active, or the loader could not acquire access for the call or its policy callback.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The page configuration, player, inventory, item, or policy data is unavailable. A native operation, consistency check, or internal exception can also cause this result.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>The loader caught a fault, or the page policy callback returned an invalid decision.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/inventory">All functions of InventoryService</a></p>

