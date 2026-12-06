---
title: SharedEvents::ItemTooltipAnchor
description: Selects the tooltip line to place an item text addition next to.
published: true
date: '2026-12-06T23:09:16.386Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:16.386Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/shared_events.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">None</span></td><td>0</td><td>Do not look for a named line. Use this with Top or Bottom.</td></tr>
<tr><td><span class="d2rl-type">Defense</span></td><td>1</td><td>The line that shows the item's defense.</td></tr>
<tr><td><span class="d2rl-type">Damage</span></td><td>2</td><td>The line that shows damage, such as one-hand or two-hand damage.</td></tr>
<tr><td><span class="d2rl-type">ChanceToBlock</span></td><td>3</td><td>The line that shows the item's chance to block.</td></tr>
<tr><td><span class="d2rl-type">Durability</span></td><td>4</td><td>The line that shows current and maximum durability.</td></tr>
<tr><td><span class="d2rl-type">Quantity</span></td><td>5</td><td>The line that shows the stack quantity.</td></tr>
<tr><td><span class="d2rl-type">RequiredStrength</span></td><td>6</td><td>The line that shows the strength required to equip the item.</td></tr>
<tr><td><span class="d2rl-type">RequiredDexterity</span></td><td>7</td><td>The line that shows the dexterity required to equip the item.</td></tr>
<tr><td><span class="d2rl-type">RequiredLevel</span></td><td>8</td><td>The line that shows the level required to use the item.</td></tr>
<tr><td><span class="d2rl-type">AttackSpeed</span></td><td>9</td><td>The line that names the weapon's attack speed.</td></tr>
<tr><td><span class="d2rl-type">Sockets</span></td><td>10</td><td>The socket line, which can also include the ethereal label.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/shared-events/item-tooltip-listener">SharedEvents::ItemTooltipListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/shared-events">All types of D2RLPlugin/shared_events.h</a></p>

