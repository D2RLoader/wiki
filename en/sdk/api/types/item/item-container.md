---
title: Items::ItemContainer
description: >-
  Identifies an item's location as classified by D2RLoader or selects a
  destination for an item.
published: true
date: '2026-12-06T23:08:52.404Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:52.404Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Unknown</span></td><td>0</td><td>D2RLoader could not classify the location, or there is no item to locate.</td></tr>
<tr><td><span class="d2rl-type">Equipment</span></td><td>1</td><td>An equipped slot, such as a weapon or armor slot.</td></tr>
<tr><td><span class="d2rl-type">Cursor</span></td><td>2</td><td>The item held on the player's cursor.</td></tr>
<tr><td><span class="d2rl-type">Belt</span></td><td>3</td><td>A slot in the player's belt.</td></tr>
<tr><td><span class="d2rl-type">Inventory</span></td><td>4</td><td>The player's main inventory grid.</td></tr>
<tr><td><span class="d2rl-type">Cube</span></td><td>5</td><td>The storage grid inside the Horadric Cube.</td></tr>
<tr><td><span class="d2rl-type">Trade</span></td><td>6</td><td>The player's trade inventory page.</td></tr>
<tr><td><span class="d2rl-type">PersonalStash</span></td><td>7</td><td>The character's own stash grid.</td></tr>
<tr><td><span class="d2rl-type">SharedStash</span></td><td>8</td><td>A stash tab shared between characters.</td></tr>
<tr><td><span class="d2rl-type">CustomPage</span></td><td>9</td><td>A custom inventory page provided by D2RLoader.</td></tr>
<tr><td><span class="d2rl-type">Ground</span></td><td>10</td><td>The item is on the ground in the game world.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/item/ground-pickup-result">Items::GroundPickupResult</a></li>
<li><a href="/en/sdk/api/types/item/item-destination">Items::ItemDestination</a></li>
<li><a href="/en/sdk/api/types/item/item-info">Items::ItemInfo</a></li>
<li><a href="/en/sdk/api/types/item-interactions/item-interaction-event">ItemInteractions::ItemInteractionEvent</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

