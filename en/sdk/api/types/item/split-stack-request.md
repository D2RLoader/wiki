---
title: Items::SplitStackRequest
description: >-
  Describes the plugin's request to split a stored stack onto an empty cursor.
  The source keeps its saved identity.
published: true
date: '2026-12-06T23:08:55.024Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:55.024Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to SplitStackRequestSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Split flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">player</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">PlayerHandle</a></td><td>The handle of the player who owns the stack and whose cursor receives the new stack.</td></tr>
<tr><td><span class="d2rl-name">sourceItem</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a></td><td>The handle of the stored, stackable item to split. It cannot be gold or have filled sockets. It keeps this handle.</td></tr>
<tr><td><span class="d2rl-name">quantity</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The positive number to move to the new stack. At least one must remain in the source stack.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved. Set this field to zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/item/split-stack">ItemService.splitStack</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

