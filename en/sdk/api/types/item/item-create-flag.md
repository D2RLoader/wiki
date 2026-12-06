---
title: Items::ItemCreateFlag
description: Defines the optional bits that the plugin can set in ItemCreateSpec::flags.
published: true
date: '2026-12-06T23:08:52.549Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:52.549Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">AllowDuplicateUnique</span></td><td>1</td><td>Allows creation of a Unique item whose row was already generated in this game. Use only with Unique quality.</td></tr>
<tr><td><span class="d2rl-type">StartItem</span></td><td>2</td><td>Marks the item as a character start item, like an item from charstats.txt that a new character receives. <span class="d2rl-since">Since SDK 0.4.0</span></td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

