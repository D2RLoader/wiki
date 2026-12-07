---
title: LifecycleService
description: >-
  The 8 functions of LifecycleService, declared in
  D2RLPlugin/lifecycle_events.h.
published: true
date: '2026-12-07T00:59:38.642Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:10.416Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/lifecycle-events">Types of lifecycle_events.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/result">Result</a> LifecycleService.<a href="/en/sdk/api/services/lifecycle/register-character-created-listener">registerCharacterCreatedListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/character-created-listener">const CharacterCreatedListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events">ListenerHandle*</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Registers a listener for the creation of a new character. Loading an existing character does not send this event.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/result">Result</a> LifecycleService.<a href="/en/sdk/api/services/lifecycle/register-data-tables-loaded-listener">registerDataTablesLoadedListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/data-tables-loaded-listener">const DataTablesLoadedListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events">ListenerHandle*</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Registers a listener for each completed data-table load, including reloads.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/result">Result</a> LifecycleService.<a href="/en/sdk/api/services/lifecycle/register-gameplay-event-listener">registerGameplayEventListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/gameplay-event-listener">const GameplayEventListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events">ListenerHandle*</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Registers a listener for one kind of local gameplay event.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-server" title="Server (host)"></span><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/result">Result</a> LifecycleService.<a href="/en/sdk/api/services/lifecycle/register-monster-death-listener">registerMonsterDeathListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/monster-death-listener">const MonsterDeathListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events">ListenerHandle*</a> handle ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Registers a listener for monster deaths after D2R processes the normal drop.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/result">Result</a> LifecycleService.<a href="/en/sdk/api/services/lifecycle/unregister-character-created-listener">unregisterCharacterCreatedListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events">ListenerHandle</a> handle ) <span class="d2rl-flag">v0.4.0</span></div>
<p>Removes a character-created listener owned by the calling plugin.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/result">Result</a> LifecycleService.<a href="/en/sdk/api/services/lifecycle/unregister-data-tables-loaded-listener">unregisterDataTablesLoadedListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events">ListenerHandle</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Removes a data-table load listener owned by the calling plugin.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/result">Result</a> LifecycleService.<a href="/en/sdk/api/services/lifecycle/unregister-gameplay-event-listener">unregisterGameplayEventListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events">ListenerHandle</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Removes a gameplay listener owned by the calling plugin.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/result">Result</a> LifecycleService.<a href="/en/sdk/api/services/lifecycle/unregister-monster-death-listener">unregisterMonsterDeathListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events">ListenerHandle</a> handle ) <span class="d2rl-flag">v0.3.0</span></div>
<p>Removes a monster-death listener owned by the calling plugin.</p>
</div>

