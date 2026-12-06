---
title: ItemService
description: The 13 functions of ItemService, declared in D2RLPlugin/item.h.
published: true
date: '2026-12-06T23:08:08.383Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:08.383Z'
---

<table class="d2rl-functions"><thead><tr><th>Function</th><th>What it does</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/item/augment-item-affix">augmentItemAffix</a></td><td>Adds one eligible prefix or suffix to a Magic or Rare item without changing its handle, saved identity, or seeds. It can also consume all or part of a separate payment item.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/item/create-item">createItem</a></td><td>Creates an item for a player and places it at the requested destination.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/item/destroy-item">destroyItem</a></td><td>Destroys a whole item associated with the player. It accepts stored items, cursor items, and ground items.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/item/edit-item">editItem</a></td><td>Changes selected fields of a stored item or cursor item. Its handle, runtime ID, and socket contents stay intact.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/item/edit-native-item">editNativeItem</a></td><td>Gives a synchronous callback a native pointer to an existing item on the game thread.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/item/execute-existing-item-transaction">executeExistingItemTransaction</a></td><td>Debits, edits, or moves items in one batch while keeping their handles and native identities.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/item/execute-transaction">executeTransaction</a></td><td>Consumes items or part of a stack and creates new items for the same player in one exchange.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/item/get-item-details">getItemDetails</a></td><td>Copies an item's low-quality and runeword information and the entries in its own magic stat lists. Entries can repeat a stat ID and layer. They are not the item's final stat totals.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/item/get-item-info">getItemInfo</a></td><td>Copies the current identity, location, and basic properties of a live item.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/item/get-item-preview-tooltip">getItemPreviewTooltip</a></td><td>Builds a tooltip from a temporary display item. It does not create an item handle or change gameplay items, unique-drop flags, or player inventory.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/item/get-item-tooltip">getItemTooltip</a></td><td>Builds a read-only tooltip snapshot for a live item of the local player or its stash. It shows item values regardless of Ctrl or controller input.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/item/pick-up-ground-item">pickUpGroundItem</a> <span class="d2rl-new">NEW</span></td><td>Picks up one ground item for a player. D2R moves it and sends the same item packets as for a click.</td><td>0.5.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/item/split-stack">splitStack</a></td><td>Moves part of a stored stack to an empty cursor. The source keeps its handle and saved identity.</td><td>0.3.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">The types of D2RLPlugin/item.h</a></p>

