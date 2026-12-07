---
title: ItemService.getItemDetails
description: >-
  Copies an item's low-quality and runeword information and the entries in its
  own magic stat lists. Entries can repeat a stat ID and layer. They are not the
  item's final stat totals.
published: true
date: '2026-12-07T00:59:36.287Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:09.576Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> getItemDetails( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a> item, <a class="d2rl-type" href="/en/sdk/api/types/item/item-details">ItemDetails*</a> details, <a class="d2rl-type" href="/en/sdk/api/types/item/item-stat-value">ItemStatValue*</a> stats, <span class="d2rl-type">uint32_t</span> capacity )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>UI or game thread</span><span>After load</span><span>API v0.4.0</span><span>D2RLPlugin/item.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasItemServiceField(service, ItemServiceDetailsFieldEnd)</code> is true.</p>

<p>Pass null stats and zero capacity to read statCount first. The item can change before the next call.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a> item<br>The handle of the item to read.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/item-details">ItemDetails*</a> details<br>Receives the item details and statCount. Set structSize to ItemDetailsSize.</div></div>
<div><span class="d2rl-n">4</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/item-stat-value">ItemStatValue*</a> stats<br>Receives the stat entries. It can be null when capacity is zero.</div></div>
<div><span class="d2rl-n">5</span><div><span class="d2rl-type">uint32_t</span> capacity<br>The number of ItemStatValue entries that stats can hold. Zero requests only the details.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>details contains the snapshot. If capacity is nonzero, stats contains every entry.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or details is null, item is invalid, details is too small, or stats is null with nonzero capacity. If a nonzero capacity is too small, details still receives the required statCount.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call did not come from the UI thread or a game callback.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get an active lease for the plugin.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>Another plugin owns the handle.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>The handle no longer identifies the same live item in this session.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not read the handle, item data, stat entries, or required game tables.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault, for example while reading or writing details or writing stats.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/item">All functions of ItemService</a></p>

