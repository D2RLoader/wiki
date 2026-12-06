---
title: ItemService.executeTransaction
description: >-
  Consumes items or part of a stack and creates new items for the same player in
  one exchange.
published: true
date: '2026-12-06T23:08:09.440Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:09.440Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> executeTransaction( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/item/transaction">const Transaction*</a> transaction, <a class="d2rl-type" href="/en/sdk/api/types/item/transaction-result">TransactionResult*</a> result )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Game thread</span><span>After load</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<p>A non-stackable item has a logical quantity of one. Whole inputs must be stored or on the cursor. RejectIfNotEmpty protects socket contents when the whole item is consumed. DestroyContents deletes them. Outputs use the same destinations as createItem. The output buffer must hold every requested handle. If staging fails, D2RLoader removes staged outputs and tries to restore detached inputs. D2RLoader writes the output handles only after the exchange commits.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/transaction">const Transaction*</a> transaction<br>The exchange. Pass 1 to 64 inputs and 0 to 64 outputs. All output specs use the same structSize. Set structSize to TransactionSize. outputs and outputItems can be null when outputCount is zero.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/transaction-result">TransactionResult*</a> result<br>Receives the output count. Set structSize to TransactionResultSize.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2R committed the exchange. transaction.outputItems contains the new handles.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>An input has protected socket contents, a forced Unique already appeared, or an output cannot be placed.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>D2R could not find an output item code, shared-stash tab, or custom-page policy registration.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>An input cannot be consumed as requested, or an output item or destination is unsupported.</td></tr>
<tr><td><span class="d2rl-type">PolicyRejected</span></td><td>A custom page does not allow an output item.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>A pointer, size, handle, flag, quantity, or output spec is invalid. An input handle is repeated, or the output buffer has too few slots.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call is outside a game callback, or a custom-page policy registration is not active.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get an active lease for the plugin or a custom-page policy owner.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>Another plugin owns a handle, or an input belongs to a different player.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>A handle no longer identifies the same live player or item in this session.</td></tr>
<tr><td><span class="d2rl-type">NotAuthoritative</span></td><td>The session is not a local game or a TCP/IP host.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not stage the exchange, read required data, or create, place, or register an output.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault or a page policy gave an invalid decision. An output write can fail after the exchange commits.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/item">All functions of ItemService</a></p>

