---
title: ItemService.destroyItem
description: >-
  Destroys a whole item associated with the player. It accepts stored items,
  cursor items, and ground items.
published: true
date: '2026-12-06T23:08:08.883Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:08.883Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> destroyItem( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a> player, <a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a> item, <a class="d2rl-type" href="/en/sdk/api/types/item/socketed-item-policy">SocketedItemPolicy</a> socketedItemPolicy )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Game thread</span><span>After load</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<p>For a ground item, use a handle associated with the player, such as one returned by createItem for that player.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a> player<br>The player associated with the item handle.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a> item<br>The handle of the item to destroy.</div></div>
<div><span class="d2rl-n">4</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/socketed-item-policy">SocketedItemPolicy</a> socketedItemPolicy<br>Use RejectIfNotEmpty to protect socketed items. DestroyContents also deletes the contents.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2R destroyed the item.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>The item has socket contents and the policy is RejectIfNotEmpty.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The item is in another inventory, such as shared stash, or its location cannot be detached.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null, a handle is invalid, or socketedItemPolicy is not recognized.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call did not come from a game callback.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get an active lease for the plugin.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>Another plugin owns a handle, or the item belongs to a different player.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>A handle no longer identifies the same live player or item in this session.</td></tr>
<tr><td><span class="d2rl-type">NotAuthoritative</span></td><td>The session is not a local game or a TCP/IP host.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not prepare the player, read a handle, or detach the item.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/item">All functions of ItemService</a></p>

