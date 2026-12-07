---
title: Types of handles.h
description: 'The types of D2RLPlugin/handles.h: 2 handles.'
published: true
date: '2026-12-07T01:37:46.461Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:42.782Z'
---

<h2>Handles</h2>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>What it is</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">ItemHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies an item to the plugin that received this handle from D2RLoader. The handle is not a native pointer or game unit ID. It becomes stale when the session changes or the item is gone. InvalidItemHandle (zero) does not identify an item.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-type">PlayerHandle</span> = <span class="d2rl-type">uint64_t</span></td><td>Identifies a player to the plugin that received this handle from D2RLoader. The handle is not a native pointer or game unit ID. It becomes stale when the session changes or the player is gone. InvalidPlayerHandle (zero) does not identify a player.</td><td>0.2.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types">All types</a></p>

