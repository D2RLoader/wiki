---
title: Items::Result
description: >-
  Reports the outcome of an item service call. Each function lists the results
  it can return.
published: true
date: '2026-12-06T23:08:54.554Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:54.554Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>The service completed the requested operation.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>A required argument is missing or an input fails validation.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>2</td><td>The service cannot perform this operation for the requested item, location, or options.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>3</td><td>The service could not obtain required game data, resources, or runtime state, or a native step failed.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>4</td><td>The requested operation conflicts with the current game state, such as an occupied cursor.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>5</td><td>The item code or registration is unknown, or the item or location could not be found or reached.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>6</td><td>The current thread, game scope, or page state prevents the call.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>7</td><td>The plugin is not active or D2RLoader could not obtain access for it.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>8</td><td>The handle does not belong to the calling plugin or the required player.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>9</td><td>The handle no longer identifies the same live player or item in the current session.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>10</td><td>A fault occurred during the call or a callback, for example while reading input or writing output.</td></tr>
<tr><td><span class="d2rl-type">PolicyRejected</span></td><td>11</td><td>The custom page policy did not allow the item placement.</td></tr>
<tr><td><span class="d2rl-type">NotAuthoritative</span></td><td>12</td><td>The operation requires a local game or a game hosted by this process.</td></tr>
<tr><td><span class="d2rl-type">BufferTooSmall</span></td><td>13</td><td>The tooltip buffer is absent or too small for the text and its null terminator. <span class="d2rl-since">Since SDK 0.4.0</span></td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/item/augment-item-affix">ItemService.augmentItemAffix</a></li>
<li><a href="/en/sdk/api/services/item/create-item">ItemService.createItem</a></li>
<li><a href="/en/sdk/api/services/item/destroy-item">ItemService.destroyItem</a></li>
<li><a href="/en/sdk/api/services/item/edit-item">ItemService.editItem</a></li>
<li><a href="/en/sdk/api/services/item/edit-native-item">ItemService.editNativeItem</a></li>
<li><a href="/en/sdk/api/services/item/execute-existing-item-transaction">ItemService.executeExistingItemTransaction</a></li>
<li><a href="/en/sdk/api/services/item/execute-transaction">ItemService.executeTransaction</a></li>
<li><a href="/en/sdk/api/services/item/get-item-details">ItemService.getItemDetails</a></li>
<li><a href="/en/sdk/api/services/item/get-item-info">ItemService.getItemInfo</a></li>
<li><a href="/en/sdk/api/services/item/get-item-preview-tooltip">ItemService.getItemPreviewTooltip</a></li>
<li><a href="/en/sdk/api/services/item/get-item-tooltip">ItemService.getItemTooltip</a></li>
<li><a href="/en/sdk/api/services/item/pick-up-ground-item">ItemService.pickUpGroundItem</a></li>
<li><a href="/en/sdk/api/services/item/split-stack">ItemService.splitStack</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

