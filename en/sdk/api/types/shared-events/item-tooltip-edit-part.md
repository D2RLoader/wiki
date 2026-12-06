---
title: SharedEvents::ItemTooltipEditPart
description: >-
  Identifies which piece of the displayed item tooltip D2RLoader gives to an
  edit listener. D2RLoader sends line edits during formatting, then sends the
  body edit after adding plugin text.
published: true
date: '2026-12-06T23:09:17.119Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:17.119Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.5.0</span><span>D2RLPlugin/shared_events.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Body</span></td><td>0</td><td>The complete item text after line edits and text additions. It excludes the action footer and can contain grouped lines.</td></tr>
<tr><td><span class="d2rl-type">Stat</span></td><td>1</td><td>A single stat line, with the native stat ID, parameter, and value from the source item.</td></tr>
<tr><td><span class="d2rl-type">Defense</span></td><td>2</td><td>The defense line, with defense in display units.</td></tr>
<tr><td><span class="d2rl-type">WeaponDamage</span></td><td>3</td><td>A weapon damage line, with the two displayed endpoints.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/shared-events/item-tooltip-edit-event">SharedEvents::ItemTooltipEditEvent</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/shared-events">All types of D2RLPlugin/shared_events.h</a></p>

