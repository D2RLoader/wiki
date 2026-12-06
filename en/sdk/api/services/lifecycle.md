---
title: LifecycleService
description: >-
  The 8 functions of LifecycleService, declared in
  D2RLPlugin/lifecycle_events.h.
published: true
date: '2026-12-06T23:08:10.416Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:10.416Z'
---

<table class="d2rl-functions"><thead><tr><th>Function</th><th>What it does</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/lifecycle/register-character-created-listener">registerCharacterCreatedListener</a></td><td>Registers a listener for the creation of a new character. Loading an existing character does not send this event.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/lifecycle/register-data-tables-loaded-listener">registerDataTablesLoadedListener</a></td><td>Registers a listener for each completed data-table load, including reloads.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-client" title="Client"></span><a href="/en/sdk/api/services/lifecycle/register-gameplay-event-listener">registerGameplayEventListener</a></td><td>Registers a listener for one kind of local gameplay event.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a href="/en/sdk/api/services/lifecycle/register-monster-death-listener">registerMonsterDeathListener</a></td><td>Registers a listener for monster deaths after D2R processes the normal drop.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/lifecycle/unregister-character-created-listener">unregisterCharacterCreatedListener</a></td><td>Removes a character-created listener owned by the calling plugin.</td><td>0.4.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/lifecycle/unregister-data-tables-loaded-listener">unregisterDataTablesLoadedListener</a></td><td>Removes a data-table load listener owned by the calling plugin.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/lifecycle/unregister-gameplay-event-listener">unregisterGameplayEventListener</a></td><td>Removes a gameplay listener owned by the calling plugin.</td><td>0.2.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/lifecycle/unregister-monster-death-listener">unregisterMonsterDeathListener</a></td><td>Removes a monster-death listener owned by the calling plugin.</td><td>0.3.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/lifecycle-events">The types of D2RLPlugin/lifecycle_events.h</a></p>

