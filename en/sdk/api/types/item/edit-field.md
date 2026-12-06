---
title: Items::EditField
description: >-
  Defines the bits that select which fields a plugin requests to change in an
  item edit.
published: true
date: '2026-12-06T23:08:50.861Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:50.861Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Quantity</span></td><td>1</td><td>Sets the stack quantity or amount of gold from ItemEdit::quantity.</td></tr>
<tr><td><span class="d2rl-type">Durability</span></td><td>2</td><td>Sets the item's current durability, not its maximum durability.</td></tr>
<tr><td><span class="d2rl-type">Identified</span></td><td>4</td><td>Sets or clears the identified state from the ItemStateIdentified bit in stateFlags.</td></tr>
<tr><td><span class="d2rl-type">ItemLevel</span></td><td>8</td><td>Sets the native item level, distinct from the level required to use the item.</td></tr>
<tr><td><span class="d2rl-type">Sockets</span></td><td>16</td><td>Uses ItemEdit::socketCount as the exact total number of sockets.</td></tr>
<tr><td><span class="d2rl-type">Ethereal</span></td><td>32</td><td>Uses the ItemStateEthereal bit in stateFlags. An already ethereal item cannot be made non-ethereal.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

