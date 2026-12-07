---
title: ItemService.splitStack
description: >-
  Moves part of a stored stack to an empty cursor. The source keeps its handle
  and saved identity.
published: true
date: '2026-12-07T01:37:18.668Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:10.275Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> splitStack( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/item/split-stack-request">const SplitStackRequest*</a> request, <a class="d2rl-type" href="/en/sdk/api/types/item/split-stack-result">SplitStackResult*</a> result )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Game thread</span><span>After load</span><span>API v0.3.0</span><span>D2RLPlugin/item.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasItemServiceField(service, ItemServiceSplitStackFieldEnd)</code> is true.</p>

<p>The new stack has its own saved identity. If the final checks fail, D2RLoader removes the copy and tries to restore the source quantity.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/split-stack-request">const SplitStackRequest*</a> request<br>The player, the source item, and a quantity that leaves at least one in the source stack. Set structSize to SplitStackRequestSize.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/split-stack-result">SplitStackResult*</a> result<br>Receives the cursor handle and remaining quantity. Set structSize to SplitStackResultSize.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The new stack is on the cursor and the source quantity decreased.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>The cursor is occupied.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The item is not stored in the player's own inventory, is not a stack, is gold, or has contents in its sockets.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>A required pointer, size, handle, or flag is invalid, or the quantity is zero or too large.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call did not come from a game callback.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get an active lease for the plugin.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>Another plugin owns a handle, or the source belongs to a different player.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>A handle no longer identifies the same live player or item in this session.</td></tr>
<tr><td><span class="d2rl-type">NotAuthoritative</span></td><td>The session is not a local game or a TCP/IP host.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not prepare the player, read the stack, or create, verify, place, or register the copy.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call. The result write can fail after the split commits.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/item">All functions of ItemService</a></p>

