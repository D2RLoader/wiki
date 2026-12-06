---
title: ItemService.editItem
description: >-
  Changes selected fields of a stored item or cursor item. Its handle, runtime
  ID, and socket contents stay intact.
published: true
date: '2026-12-06T23:08:09.017Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:09.017Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> editItem( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a> player, <a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a> item, <a class="d2rl-type" href="/en/sdk/api/types/item/item-edit">const ItemEdit*</a> edit )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Game thread</span><span>After load</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<p>You can change quantity, durability, identified state, item level, or socket count, or turn ethereal on. You cannot turn ethereal off. Shared-stash items are not supported.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a> player<br>The player who owns the item.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a> item<br>The handle of the item to change.</div></div>
<div><span class="d2rl-n">4</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/item-edit">const ItemEdit*</a> edit<br>The fields and values to change. Set structSize to ItemEditSize.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2R applied the edit.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The item is not stored or on the cursor, or it cannot take the requested stack, socket, or ethereal change. If socket application fails, an earlier ethereal change can remain.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or edit is null, a handle is invalid, or a size, flag, field, or value is invalid.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call did not come from a game callback.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get an active lease for the plugin.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>Another plugin owns a handle, or the item belongs to a different player.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>A handle no longer identifies the same live player or item in this session.</td></tr>
<tr><td><span class="d2rl-type">NotAuthoritative</span></td><td>The session is not a local game or a TCP/IP host.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not prepare the player, read a handle, or read a valid current quantity.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault, for example while reading edit.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/item">All functions of ItemService</a></p>

