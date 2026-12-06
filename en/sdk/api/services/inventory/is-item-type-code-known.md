---
title: InventoryService.isItemTypeCodeKnown
description: Tests whether the active RotW ItemTypes table contains an item type code.
published: true
date: '2026-12-06T23:08:07.482Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:07.482Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> isItemTypeCodeKnown( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/inventory/item-type-four-cc">ItemTypeFourCC</a> itemType, <span class="d2rl-type">bool*</span> known )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>UI or game thread</span><span>After load</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<p>Call on the UI thread or the game thread. D2RLoader does not check the calling thread. The call reads the table rows in place, and a table reload can free them while a different thread reads them.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/item-type-four-cc">ItemTypeFourCC</a> itemType<br>An item type code of 1 to 4 ASCII bytes, padded with zeros if shorter than 4 bytes.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">bool*</span> known<br>Non-null output. The loader first writes false.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>known is true for a matching row and false if there is no match.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The table is missing or empty, or an internal exception prevented the lookup.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or known is null.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The loader could not acquire access to an active plugin.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>The loader caught a fault, for example while writing known.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/inventory">All functions of InventoryService</a></p>

