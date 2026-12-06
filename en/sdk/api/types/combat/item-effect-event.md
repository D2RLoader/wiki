---
title: Combat::ItemEffectEvent
description: >-
  Describes a call to an item or skill effect handler before it runs. D2RLoader
  fills the event. The listener can change action to skip the handler.
published: true
date: '2026-12-06T23:08:30.433Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:30.433Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<p>Mirrored Blades uses its own rule for Crushing Blow in place of handler 16. It still sends this event with handler 16.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of the event in bytes. D2RLoader sets it to ItemEffectEventSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Event flags. D2RLoader sets this field to zero.</td></tr>
<tr><td><span class="d2rl-name">handler</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's effect handler index, from 1 to LastItemEffectHandler.</td></tr>
<tr><td><span class="d2rl-name">eventType</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The game's unit event number, such as the event selected by itemevent1 or itemevent2 for an item stat.</td></tr>
<tr><td><span class="d2rl-name">owner</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/unit-identity">Lifecycle::UnitIdentity</a></td><td>The identity of the unit that has the effect. Its type is Invalid if the caller supplies no owner.</td></tr>
<tr><td><span class="d2rl-name">target</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/unit-identity">Lifecycle::UnitIdentity</a></td><td>The identity of the other unit in the event. Its type is Invalid if the event has no other unit.</td></tr>
<tr><td><span class="d2rl-name">game</span></td><td><span class="d2rl-type">void*</span></td><td>The native Game pointer supplied to the effect handler.</td></tr>
<tr><td><span class="d2rl-name">ownerUnit</span></td><td><span class="d2rl-type">void*</span></td><td>The native Unit pointer for the owner, or null if no owner is supplied.</td></tr>
<tr><td><span class="d2rl-name">targetUnit</span></td><td><span class="d2rl-type">void*</span></td><td>The native Unit pointer for the other unit, or null if there is none.</td></tr>
<tr><td><span class="d2rl-name">damage</span></td><td><span class="d2rl-type">const void*</span></td><td>The game's damage data for the unit event, if supplied. It can be null and is valid only during the callback.</td></tr>
<tr><td><span class="d2rl-name">argument</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The argument supplied to the handler. For an item stat, bits 32 to 47 hold the stat ID. Bits 0 to 31 hold the stat layer.</td></tr>
<tr><td><span class="d2rl-name">arg1</span></td><td><span class="d2rl-type">int32_t</span></td><td>The first signed 32-bit parameter of the handler. Item stat registrations supply zero.</td></tr>
<tr><td><span class="d2rl-name">arg2</span></td><td><span class="d2rl-type">int32_t</span></td><td>The second signed 32-bit parameter of the handler. Item stat registrations supply zero. Handler 9 reads the bits of this parameter as the cast ID.</td></tr>
<tr><td><span class="d2rl-name">action</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/combat/item-effect-action">ItemEffectAction</a></td><td>The rule for the handler call. D2RLoader starts with Native. The listener can change it.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for future use. D2RLoader sets it to zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/combat/item-effect-callback">Combat::ItemEffectCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/combat">All types of D2RLPlugin/combat.h</a></p>

