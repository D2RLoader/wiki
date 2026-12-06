---
title: Lifecycle::GameplayEventKind
description: >-
  Selects one of the local gameplay events that D2RLoader observes on the
  client.
published: true
date: '2026-12-06T23:08:58.964Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:58.964Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/lifecycle_events.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">GameJoined</span></td><td>1</td><td>D2RLoader observed a new client game session. The event does not include a player ID.</td></tr>
<tr><td><span class="d2rl-type">GameLeft</span></td><td>2</td><td>The previous client game session ended. The event describes the session that ended.</td></tr>
<tr><td><span class="d2rl-type">LocalPlayerReady</span></td><td>3</td><td>D2RLoader found the local player unit. D2RLoader reports the initial act after this event.</td></tr>
<tr><td><span class="d2rl-type">ActChanged</span></td><td>4</td><td>Reports the initial act or a change in the local player's act.</td></tr>
<tr><td><span class="d2rl-type">LevelChanged</span></td><td>5</td><td>Reports the first known area or a change in the local player's area. The first event waits until the area is known.</td></tr>
<tr><td><span class="d2rl-type">PlayerResurrected</span></td><td>6</td><td>The local player changed from Death or Dead to another animation mode.</td></tr>
<tr><td><span class="d2rl-type">PlayerLevelChanged</span></td><td>7</td><td>The local player's character level changed. The first known character level does not send an event.</td></tr>
<tr><td><span class="d2rl-type">QuestCompleted</span></td><td>8</td><td>A quest's PrimaryGoalDone flag changed from zero to one. D2RLoader records existing completions when the local player becomes ready or the quest data first becomes available.</td></tr>
<tr><td><span class="d2rl-type">TownChanged</span></td><td>9</td><td>Reports the initial town status or a change in town status. It follows the LevelChanged that caused it. Later area changes with the same town status do not send this event. <span class="d2rl-since">Since SDK 0.4.0</span></td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/lifecycle-events/gameplay-event">Lifecycle::GameplayEvent</a></li>
<li><a href="/en/sdk/api/types/lifecycle-events/gameplay-event-listener">Lifecycle::GameplayEventListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/lifecycle-events">All types of D2RLPlugin/lifecycle_events.h</a></p>

