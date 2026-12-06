---
title: ItemService.createItem
description: Creates an item for a player and places it at the requested destination.
published: true
date: '2026-12-06T23:08:08.702Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:08.702Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> createItem( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a> player, <a class="d2rl-type" href="/en/sdk/api/types/item/item-create-spec">const ItemCreateSpec*</a> spec, <a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle*</a> item )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Game thread</span><span>After load</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<p>Queue the call with ThreadService::runOnGameThread. It does not require Native Hooks. Destinations include inventory, Cube, personal stash, shared stash, the current custom page, cursor, and ground. Check SharedStashWrite before using an active normal shared-stash tab. Tab numbers start at zero. Use the current sizes for both spec and its destination when writing to a shared-stash tab.</p>

<p>Forced affix IDs are one-based in the combined table. Set and Unique row numbers start at zero. RandomQualityRecord lets D2R choose a row. AllowDuplicateUnique opts out of the once-per-game rule for Uniques. Both seeds must be zero in Random mode. Deterministic mode checks that D2R kept both requested seeds. Extra properties use numeric Properties.txt IDs and roll ranges, as in cube recipes.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a> player<br>The player who receives the item.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/item-create-spec">const ItemCreateSpec*</a> spec<br>The item and destination. Set structSize to ItemCreateSpecSize and destination.structSize to ItemDestinationSize. Pass at most 64 extra properties. properties can be null when propertyCount is zero.</div></div>
<div><span class="d2rl-n">4</span><div><a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle*</a> item<br>Receives the new handle. It must not be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2R placed the item and item contains its handle.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>The destination has no room, the cursor is occupied, D2R refused placement, or the forced Unique already appeared in this game.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>D2R could not find the item code, shared-stash tab, or custom-page policy registration.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The destination or its grid is unsupported, or D2R did not produce the requested item.</td></tr>
<tr><td><span class="d2rl-type">PolicyRejected</span></td><td>The custom page does not allow the item.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>A required pointer is null, the player handle is invalid, or a size or spec value is invalid.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call is outside a game callback, or the custom-page policy registration is not active.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get an active lease for the plugin or the custom-page policy owner.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>Another plugin owns the player handle.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>The player handle no longer identifies a live player in this session.</td></tr>
<tr><td><span class="d2rl-type">NotAuthoritative</span></td><td>The session is not a local game or a TCP/IP host.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not prepare the player, read required data, or create, place, or register the item.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault or the page policy gave an invalid decision. A final write can fail after the item was placed.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/item">All functions of ItemService</a></p>

