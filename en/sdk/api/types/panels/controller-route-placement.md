---
title: Panels::ControllerRoutePlacement
description: >-
  Selects the stock controller tab that a route tab follows. The plugin supplies
  this value in ControllerRouteRegistration. Routes do not change the stock tab
  order. Pause stays the last stock tab in the stock layout.
published: true
date: '2026-12-06T23:09:10.465Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:10.465Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/panels.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Unknown</span></td><td>0</td><td>Selects no stock tab. registerControllerRoute rejects this value.</td></tr>
<tr><td><span class="d2rl-type">AfterPlayerInventory</span></td><td>1</td><td>Inserts the route tab after the player inventory tab.</td></tr>
<tr><td><span class="d2rl-type">AfterParty</span></td><td>2</td><td>Inserts the route tab after the party tab. <span class="d2rl-since">Since SDK 0.5.0</span> <span class="d2rl-new">NEW</span></td></tr>
<tr><td><span class="d2rl-type">AfterQuestLog</span></td><td>3</td><td>Inserts the route tab after the quest log tab. <span class="d2rl-since">Since SDK 0.5.0</span> <span class="d2rl-new">NEW</span></td></tr>
<tr><td><span class="d2rl-type">AfterCharacter</span></td><td>4</td><td>Inserts the route tab after the character tab. <span class="d2rl-since">Since SDK 0.5.0</span> <span class="d2rl-new">NEW</span></td></tr>
<tr><td><span class="d2rl-type">AfterSkillTree</span></td><td>5</td><td>Inserts the route tab after the skill tree tab. <span class="d2rl-since">Since SDK 0.5.0</span> <span class="d2rl-new">NEW</span></td></tr>
<tr><td><span class="d2rl-type">AfterHirelingInventory</span></td><td>6</td><td>Inserts the route tab after the hireling inventory tab. <span class="d2rl-since">Since SDK 0.5.0</span> <span class="d2rl-new">NEW</span></td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/panels/controller-route-registration">Panels::ControllerRouteRegistration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/panels">All types of D2RLPlugin/panels.h</a></p>

