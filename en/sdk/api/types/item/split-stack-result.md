---
title: Items::SplitStackResult
description: >-
  Holds the new stack and remaining quantity. The plugin supplies the buffer and
  D2RLoader fills it for splitStack.
published: true
date: '2026-12-06T23:08:55.157Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:55.157Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to SplitStackResultSize before the call. D2RLoader also writes that size.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Split result flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">cursorItem</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a></td><td>The handle of the new stack on the cursor. D2RLoader initializes it to InvalidItemHandle before the split.</td></tr>
<tr><td><span class="d2rl-name">remainingQuantity</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The quantity left in the source stack. D2RLoader initializes it to zero before the split.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved. D2RLoader writes zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/item/split-stack">ItemService.splitStack</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

