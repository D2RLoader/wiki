---
title: ItemService.executeExistingItemTransaction
description: >-
  Debits, edits, or moves items in one batch while keeping their handles and
  native identities.
published: true
date: '2026-12-06T23:08:09.292Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:09.292Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> executeExistingItemTransaction( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/item/existing-item-transaction">const ExistingItemTransaction*</a> transaction, <a class="d2rl-type" href="/en/sdk/api/types/item/existing-item-transaction-result">ExistingItemTransactionResult*</a> result )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Game thread</span><span>After load</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<p>Each handle can occur once. Debit must leave a positive quantity. Edit supports durability, identified state, and item level. Debit and Edit accept stored items and cursor items outside shared stash. Move accepts inventory, Cube, personal stash, active normal shared-stash tabs, and the current custom page. Check SharedStashWrite for moves that use shared stash. Tab numbers start at zero.</p>

<p>D2RLoader plans moves together, so items can swap cells. If a move or edit fails after changes begin, D2RLoader tries to restore the original items and locations.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/existing-item-transaction">const ExistingItemTransaction*</a> transaction<br>The batch. Pass 1 to 4,096 operations with the same structSize for every operation. Set structSize to ExistingItemTransactionSize.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/existing-item-transaction-result">ExistingItemTransactionResult*</a> result<br>Receives the committed count and the failing operation index, if known. Set structSize to ExistingItemTransactionResultSize. On a reported failure, the committed count is zero and failureIndex is NoFailedOperation if no operation could be identified.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>Every operation committed. failureIndex is NoFailedOperation.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>An item does not fit, or the operations use incompatible grids or custom pages.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>A debit would consume the whole item, or the batch uses an unsupported location or grid.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>A shared-stash tab or custom-page policy registration was not found.</td></tr>
<tr><td><span class="d2rl-type">PolicyRejected</span></td><td>The custom page does not allow the item.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>A required pointer, size, handle, flag, operation, or value is invalid. This also covers repeated handles.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call is outside a game callback, or the custom-page registration is not active or current.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get an active lease for the plugin or the custom-page policy owner.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>Another plugin owns a handle, or an item belongs to a different player.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>A handle no longer identifies the same live player or item in this session.</td></tr>
<tr><td><span class="d2rl-type">NotAuthoritative</span></td><td>The session is not a local game or a TCP/IP host.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not prepare the batch, read required data, finish a change, or restore an item.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault or the page policy gave an invalid decision. The result write can fail after the batch commits.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/item">All functions of ItemService</a></p>

