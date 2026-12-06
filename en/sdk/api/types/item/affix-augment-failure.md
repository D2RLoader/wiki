---
title: Items::AffixAugmentFailure
description: >-
  Gives a more specific reason for a failure from augmentItemAffix when
  D2RLoader can report one.
published: true
date: '2026-12-06T23:08:50.129Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:50.129Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/item.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">None</span></td><td>0</td><td>No specific failure is recorded. Use the service result to determine whether the operation succeeded.</td></tr>
<tr><td><span class="d2rl-type">InvalidRequest</span></td><td>1</td><td>The request, calling conditions, or requested affix limits are invalid for this call.</td></tr>
<tr><td><span class="d2rl-type">InvalidItem</span></td><td>2</td><td>The target handle could not be resolved, or the target's location, quality, or state is not supported.</td></tr>
<tr><td><span class="d2rl-type">AtCapacity</span></td><td>3</td><td>The item already has at least as many affixes as the effective total limit allows.</td></tr>
<tr><td><span class="d2rl-type">SideAtCapacity</span></td><td>4</td><td>The requested prefix or suffix side has reached its effective limit.</td></tr>
<tr><td><span class="d2rl-type">UnknownAffix</span></td><td>5</td><td>The explicit ID does not identify a usable row in the game's combined affix table.</td></tr>
<tr><td><span class="d2rl-type">IneligibleAffix</span></td><td>6</td><td>The requested affix is on the wrong side or fails the item's eligibility rules.</td></tr>
<tr><td><span class="d2rl-type">NoEligibleAffix</span></td><td>7</td><td>The random selection did not find an eligible affix on a side with room.</td></tr>
<tr><td><span class="d2rl-type">NativeApplyFailed</span></td><td>8</td><td>A native step failed, such as preparing the temporary copy or applying the requested affix.</td></tr>
<tr><td><span class="d2rl-type">InvariantMismatch</span></td><td>9</td><td>The trial copy or the change failed a check of the expected item state or stat values.</td></tr>
<tr><td><span class="d2rl-type">PaymentFailed</span></td><td>10</td><td>D2RLoader could not validate or stage the payment.</td></tr>
<tr><td><span class="d2rl-type">RollbackFailed</span></td><td>11</td><td>D2RLoader cannot guarantee an unchanged state, or a previous failure of this kind blocked changes for this session.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/item/affix-augment-result">Items::AffixAugmentResult</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

