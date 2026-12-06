---
title: Combat::ProcResult
description: Reports the stage or outcome of an item skill cast. D2RLoader sets this value.
published: true
date: '2026-12-06T23:08:31.452Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:31.452Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Pending</span></td><td>0</td><td>The roll succeeded and the cast is ready to start. This is the only stage where edits take effect.</td></tr>
<tr><td><span class="d2rl-type">Cast</span></td><td>1</td><td>The game's cast function reported successful setup, including running the start handlers. A skill that starts and then has no effect still counts as Cast.</td></tr>
<tr><td><span class="d2rl-type">Failed</span></td><td>2</td><td>The game's cast function reported failure.</td></tr>
<tr><td><span class="d2rl-type">Cancelled</span></td><td>3</td><td>A listener stopped the cast before the game attempted it.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/combat/proc-cast-event">Combat::ProcCastEvent</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/combat">All types of D2RLPlugin/combat.h</a></p>

