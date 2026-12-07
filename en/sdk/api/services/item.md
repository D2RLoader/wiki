---
title: ItemService
description: The 13 functions of ItemService, declared in D2RLPlugin/item.h.
published: true
date: '2026-12-07T00:59:33.040Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:08.383Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/item">Types of item.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> ItemService.<a href="/en/sdk/api/services/item/augment-item-affix">augmentItemAffix</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/item/affix-augment-request">const AffixAugmentRequest*</a> request, <a class="d2rl-type" href="/en/sdk/api/types/item/affix-augment-result">AffixAugmentResult*</a> result ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Adds one eligible prefix or suffix to a Magic or Rare item without changing its handle, saved identity, or seeds. It can also consume all or part of a separate payment item.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> ItemService.<a href="/en/sdk/api/services/item/create-item">createItem</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a> player, <a class="d2rl-type" href="/en/sdk/api/types/item/item-create-spec">const ItemCreateSpec*</a> spec, <a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle*</a> item ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Creates an item for a player and places it at the requested destination.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> ItemService.<a href="/en/sdk/api/services/item/destroy-item">destroyItem</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a> player, <a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a> item, <a class="d2rl-type" href="/en/sdk/api/types/item/socketed-item-policy">SocketedItemPolicy</a> socketedItemPolicy ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Destroys a whole item associated with the player. It accepts stored items, cursor items, and ground items.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> ItemService.<a href="/en/sdk/api/services/item/edit-item">editItem</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a> player, <a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a> item, <a class="d2rl-type" href="/en/sdk/api/types/item/item-edit">const ItemEdit*</a> edit ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Changes selected fields of a stored item or cursor item. Its handle, runtime ID, and socket contents stay intact.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> ItemService.<a href="/en/sdk/api/services/item/edit-native-item">editNativeItem</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a> item, <a class="d2rl-type" href="/en/sdk/api/types/item/native-item-edit-callback">NativeItemEditCallback</a> callback, <span class="d2rl-type">void*</span> userData ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Gives a synchronous callback a native pointer to an existing item on the game thread.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> ItemService.<a href="/en/sdk/api/services/item/execute-existing-item-transaction">executeExistingItemTransaction</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/item/existing-item-transaction">const ExistingItemTransaction*</a> transaction, <a class="d2rl-type" href="/en/sdk/api/types/item/existing-item-transaction-result">ExistingItemTransactionResult*</a> result ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Debits, edits, or moves items in one batch while keeping their handles and native identities.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> ItemService.<a href="/en/sdk/api/services/item/execute-transaction">executeTransaction</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/item/transaction">const Transaction*</a> transaction, <a class="d2rl-type" href="/en/sdk/api/types/item/transaction-result">TransactionResult*</a> result ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Consumes items or part of a stack and creates new items for the same player in one exchange.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> ItemService.<a href="/en/sdk/api/services/item/get-item-details">getItemDetails</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a> item, <a class="d2rl-type" href="/en/sdk/api/types/item/item-details">ItemDetails*</a> details, <a class="d2rl-type" href="/en/sdk/api/types/item/item-stat-value">ItemStatValue*</a> stats, <span class="d2rl-type">uint32_t</span> capacity ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Copies an item's low-quality and runeword information and the entries in its own magic stat lists. Entries can repeat a stat ID and layer. They are not the item's final stat totals.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> ItemService.<a href="/en/sdk/api/services/item/get-item-info">getItemInfo</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a> item, <a class="d2rl-type" href="/en/sdk/api/types/item/item-info">ItemInfo*</a> info ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Copies the current identity, location, and basic properties of a live item.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> ItemService.<a href="/en/sdk/api/services/item/get-item-preview-tooltip">getItemPreviewTooltip</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/item/item-preview-spec">const ItemPreviewSpec*</a> spec, <span class="d2rl-type">char*</span> output, <span class="d2rl-type">uint32_t</span> outputSize, <span class="d2rl-type">uint32_t*</span> requiredSize ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Builds a tooltip from a temporary display item. It does not create an item handle or change gameplay items, unique-drop flags, or player inventory.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> ItemService.<a href="/en/sdk/api/services/item/get-item-tooltip">getItemTooltip</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a> item, <span class="d2rl-type">char*</span> output, <span class="d2rl-type">uint32_t</span> outputSize, <span class="d2rl-type">uint32_t*</span> requiredSize ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Builds a read-only tooltip snapshot for a live item of the local player or its stash. It shows item values regardless of Ctrl or controller input.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> ItemService.<a href="/en/sdk/api/services/item/pick-up-ground-item">pickUpGroundItem</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/item/ground-pickup-request">const GroundPickupRequest*</a> request, <a class="d2rl-type" href="/en/sdk/api/types/item/ground-pickup-result">GroundPickupResult*</a> result ) <span class="d2rl-flag">v0.5.0</span> <span class="d2rl-flag d2rl-new">NEW</span></div>
<p>Picks up one ground item for a player. D2R moves it and sends the same item packets as for a click.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> ItemService.<a href="/en/sdk/api/services/item/split-stack">splitStack</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/item/split-stack-request">const SplitStackRequest*</a> request, <a class="d2rl-type" href="/en/sdk/api/types/item/split-stack-result">SplitStackResult*</a> result ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Moves part of a stored stack to an empty cursor. The source keeps its handle and saved identity.</p>
</div>

