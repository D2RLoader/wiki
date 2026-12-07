---
title: ItemService.getItemTooltip
description: >-
  Builds a read-only tooltip snapshot for a live item of the local player or its
  stash. It shows item values regardless of Ctrl or controller input.
published: true
date: '2026-12-07T00:59:37.468Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:09.990Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> getItemTooltip( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a> item, <span class="d2rl-type">char*</span> output, <span class="d2rl-type">uint32_t</span> outputSize, <span class="d2rl-type">uint32_t*</span> requiredSize )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>UI thread</span><span>After load</span><span>API v0.4.0</span><span>D2RLPlugin/item.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasItemServiceField(service, ItemServiceTooltipFieldEnd)</code> is true.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a> item<br>The handle of the live item.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">char*</span> output<br>Receives null-terminated UTF-8 text. It can be null to query the required size.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">uint32_t</span> outputSize<br>The buffer size in bytes, including space for the trailing null.</div></div>
<div><span class="d2rl-n">5</span><div><span class="d2rl-type">uint32_t*</span> requiredSize<br>Receives the required byte count, including the trailing null. It can be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>output contains the tooltip.</td></tr>
<tr><td><span class="d2rl-type">BufferTooSmall</span></td><td>output is null or too small. If requiredSize is not null, it receives the required byte count.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>Another plugin owns the handle, or the handle does not identify an item of the local player.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>item is InvalidItemHandle.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call is not on the UI thread, or the caller is also in a game callback and has no local player.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get an active lease for the plugin.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>A handle no longer identifies the same live player or item in this session.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not resolve the local player, read a handle, or build the tooltip, or the text exceeds 16,382 bytes before the trailing null.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault, for example while writing the buffer or required size.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/item">All functions of ItemService</a></p>

