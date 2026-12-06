---
title: Lifecycle::UnitType
description: >-
  Identifies the kind of unit in a unit identity. The unit values match D2R's
  native unit types.
published: true
date: '2026-12-06T23:09:00.011Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:00.011Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>Native (D2R)</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/lifecycle_events.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Player</span></td><td>0</td><td>A player character unit.</td></tr>
<tr><td><span class="d2rl-type">Monster</span></td><td>1</td><td>A monster unit.</td></tr>
<tr><td><span class="d2rl-type">Object</span></td><td>2</td><td>A game object unit.</td></tr>
<tr><td><span class="d2rl-type">Missile</span></td><td>3</td><td>A missile unit, for example a projectile that directly caused a death.</td></tr>
<tr><td><span class="d2rl-type">Item</span></td><td>4</td><td>An item unit.</td></tr>
<tr><td><span class="d2rl-type">Tile</span></td><td>5</td><td>A map tile unit.</td></tr>
<tr><td><span class="d2rl-type">Deleted</span></td><td>6</td><td>D2R's deleted unit type.</td></tr>
<tr><td><span class="d2rl-type">Invalid</span></td><td>4294967295</td><td>D2RLoader uses this value when no unit identity is available, for example when a death has no direct killer.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/lifecycle-events/unit-identity">Lifecycle::UnitIdentity</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/lifecycle-events">All types of D2RLPlugin/lifecycle_events.h</a></p>

