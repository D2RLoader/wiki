---
title: LifecycleService.registerCharacterCreatedListener
description: >-
  Registers a listener for the creation of a new character. Loading an existing
  character does not send this event.
published: true
date: '2026-12-07T00:59:39.039Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:10.549Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/result">Result</a> registerCharacterCreatedListener( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/character-created-listener">const CharacterCreatedListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events">ListenerHandle*</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Any thread</span><span>Load only</span><span>API v0.4.0</span><span>D2RLPlugin/lifecycle_events.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasLifecycleServiceField(service, LifecycleServiceCharacterCreatedFieldEnd)</code> is true.</p>

<p>D2RLoader calls the listener after D2R gives the character its charstats.txt start items and before the first save. Use the player handle of the event with ItemService during the callback to give more start items. Item changes, including quantity and durability changes from InventoryService, reach the client when the character joins. The character has no room yet, so an item with a Ground destination returns Unavailable. D2RLoader removes the listener when the plugin unloads.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The non-null plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/character-created-listener">const CharacterCreatedListener*</a> listener<br>A non-null pointer to the listener description. userData may be null.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events">ListenerHandle*</a> handle<br>A non-null pointer that receives the listener handle on success.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/lifecycle-events/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader registered the listener and wrote its handle.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>flags is not zero.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The plugin is already active.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>A pointer argument or callback is null, or structSize in bytes is below CharacterCreatedListenerRequiredSize.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get access to a loading or active plugin for this context.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>An internal exception prevented registration.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>A fault occurred during the call, for example when D2RLoader read listener or wrote handle.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/lifecycle">All functions of LifecycleService</a></p>

