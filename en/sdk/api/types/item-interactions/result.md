---
title: ItemInteractions::Result
description: Reports the outcome of registering or removing a listener.
published: true
date: '2026-12-06T23:08:56.898Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:56.898Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item_interactions.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>D2RLoader registered or removed the listener.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>A required argument is missing or an input fails validation.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>2</td><td>The listener has nonzero flags or reserved fields, or requests an unsupported container.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>3</td><td>D2RLoader caught an exception while creating or storing the listener.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>4</td><td>No listener has the given handle.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>5</td><td>A busy result. The listener service does not currently return this value.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>6</td><td>D2RLoader could not obtain access for the plugin in its current phase.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>7</td><td>The listener belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>8</td><td>D2RLoader caught a fault during registration, for example while reading the listener or writing the handle.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/item-interaction/register-listener">ItemInteractionService.registerListener</a></li>
<li><a href="/en/sdk/api/services/item-interaction/unregister-listener">ItemInteractionService.unregisterListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item-interactions">All types of D2RLPlugin/item_interactions.h</a></p>

