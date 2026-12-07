---
title: ItemService.getItemPreviewTooltip
description: >-
  Builds a tooltip from a temporary display item. It does not create an item
  handle or change gameplay items, unique-drop flags, or player inventory.
published: true
date: '2026-12-07T01:37:18.312Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:09.849Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> getItemPreviewTooltip( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/item/item-preview-spec">const ItemPreviewSpec*</a> spec, <span class="d2rl-type">char*</span> output, <span class="d2rl-type">uint32_t</span> outputSize, <span class="d2rl-type">uint32_t*</span> requiredSize )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>UI thread</span><span>After load</span><span>API v0.4.0</span><span>D2RLPlugin/item.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasItemServiceField(service, ItemServicePreviewTooltipFieldEnd)</code> is true.</p>

<p>D2RLoader destroys the preview before it returns. Unspecified rolls use example values. Affix IDs are one-based within MagicPrefix or MagicSuffix. Inferior quality is not accepted. Stat overrides set exact modifier totals in native units after the native properties are applied. ItemPreviewShowStatRanges requests ranges for an identified preview, where available. Ctrl, controller input, and the player's range setting do not select ranges for a preview.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/item-preview-spec">const ItemPreviewSpec*</a> spec<br>The preview. Set structSize to ItemPreviewSpecSize. Use item levels 1 to 99, at most 6 sockets, and at most 128 stat overrides. stats can be null when statCount is zero.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">char*</span> output<br>Receives null-terminated UTF-8 text. It can be null to query the required size.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">uint32_t</span> outputSize<br>The buffer size in bytes, including space for the trailing null.</div></div>
<div><span class="d2rl-n">5</span><div><span class="d2rl-type">uint32_t*</span> requiredSize<br>Receives the required byte count, including the trailing null. It can be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>output contains the preview tooltip.</td></tr>
<tr><td><span class="d2rl-type">BufferTooSmall</span></td><td>output is null or too small. If requiredSize is not null, it receives the required byte count.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The item code was not found.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>spec is null, too small, or contains an invalid value, ID, or stat array.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call is not on the UI thread, or the caller is also in a game callback and has no local player.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get an active lease for the plugin.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>The local player handle no longer identifies a live player in this session.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not get the local player or required game tables, or could not build the preview or its tooltip. Text longer than 16,382 bytes before the trailing null also gives this result.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault while reading spec, writing the outputs, or elsewhere in the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/item">All functions of ItemService</a></p>

