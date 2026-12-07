---
title: GetLevelIdFromRoomContext
description: >-
  Returns the ID of the level of an active room, for example the room context of
  a unit.
published: true
date: '2026-12-07T01:38:18.726Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:11.766Z'
---

<div class="d2rl-signature"><span class="d2rl-type">int32_t</span> GetLevelIdFromRoomContext( <span class="d2rl-type">const void*</span> roomContext )</div>

<div class="d2rl-tags"><span>Ordinal 2001</span><span>Owning thread</span><span>API v0.2.0</span><span>D2RLPlugin/reimplementation_exports.h</span></div>

<p>Call it on the thread that owns the room: the game thread for a room of the host game, the UI thread for a client room. D2RLoader does not check the calling thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">const void*</span> roomContext<br>The active room (D2R ActiveRoom), or null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">int32_t</span> <br>The level ID, or 0 when roomContext is null or the room has no logical room or no level.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/reimplementations">The list of Reimplemented functions</a></p>

