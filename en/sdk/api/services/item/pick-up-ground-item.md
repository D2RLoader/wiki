---
title: ItemService.pickUpGroundItem
description: >-
  Picks up one ground item for a player. D2R moves it and sends the same item
  packets as for a click.
published: true
date: '2026-12-07T00:59:37.857Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:10.127Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> pickUpGroundItem( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/item/ground-pickup-request">const GroundPickupRequest*</a> request, <a class="d2rl-type" href="/en/sdk/api/types/item/ground-pickup-result">GroundPickupResult*</a> result )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Game thread</span><span>After load</span><span>API v0.5.0</span><span>D2RLPlugin/item.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasItemServiceField(service, ItemServiceGroundPickupFieldEnd)</code> is true.</p>

<p>Get the item handle from InventoryService::forEachGroundItem. The cursor must be empty for both placement modes. Automatic uses normal pickup rules, such as placing a scroll in a tome or a potion in the belt. Cursor places the item on the cursor.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/ground-pickup-request">const GroundPickupRequest*</a> request<br>The player, item, placement, and reach. Set structSize to GroundPickupRequestSize. Reach is in subtiles. Zero uses 4, and the maximum is 50.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/ground-pickup-result">GroundPickupResult*</a> result<br>Receives the handle and new container. Set structSize to GroundPickupResultSize.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2R picked up the item. If it was absorbed, for example gold or a scroll added to a tome, the handle is invalid and the container is Unknown. A surviving item usually keeps its handle. The handle can also be invalid if D2RLoader could not register it.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The resolved item is not on the ground nearby, is not selectable, is out of reach, or is blocked.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>The cursor is occupied, or D2R refused pickup, for example because the item does not fit.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>A required pointer, size, handle, flag, placement, or reach is invalid.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call did not come from a game callback.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get an active lease for the plugin.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>Another plugin owns the player or item handle.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>A handle no longer identifies the same live player or item in this session.</td></tr>
<tr><td><span class="d2rl-type">NotAuthoritative</span></td><td>The session is not a local game or a TCP/IP host.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not prepare the player, read a handle, or find the player's room.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call. The result write can fail after pickup.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/item">All functions of ItemService</a></p>

