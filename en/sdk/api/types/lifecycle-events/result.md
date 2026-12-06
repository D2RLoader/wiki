---
title: Lifecycle::Result
description: Reports the outcome of registering or removing a lifecycle listener.
published: true
date: '2026-12-06T23:08:59.681Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:59.681Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/lifecycle_events.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>D2RLoader registered the listener and wrote its handle, or removed the listener.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>A required argument is missing or an input fails validation.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>2</td><td>The listener requests an unsupported event kind or has nonzero flags or reserved fields.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>3</td><td>An internal exception prevented the operation.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>4</td><td>An operation conflict. The listener functions do not currently return this value.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>5</td><td>No registration of the requested listener type matches the handle.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>6</td><td>The plugin is already active. Register listeners during D2RLoaderLoadPlugin.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>7</td><td>D2RLoader could not obtain access to the plugin for this operation.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>8</td><td>The listener belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>9</td><td>A handle that is no longer valid. The listener functions do not currently return this value.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>10</td><td>A structured exception occurred during the call, for example while reading a listener or writing its handle.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/lifecycle/register-character-created-listener">LifecycleService.registerCharacterCreatedListener</a></li>
<li><a href="/en/sdk/api/services/lifecycle/register-data-tables-loaded-listener">LifecycleService.registerDataTablesLoadedListener</a></li>
<li><a href="/en/sdk/api/services/lifecycle/register-gameplay-event-listener">LifecycleService.registerGameplayEventListener</a></li>
<li><a href="/en/sdk/api/services/lifecycle/register-monster-death-listener">LifecycleService.registerMonsterDeathListener</a></li>
<li><a href="/en/sdk/api/services/lifecycle/unregister-character-created-listener">LifecycleService.unregisterCharacterCreatedListener</a></li>
<li><a href="/en/sdk/api/services/lifecycle/unregister-data-tables-loaded-listener">LifecycleService.unregisterDataTablesLoadedListener</a></li>
<li><a href="/en/sdk/api/services/lifecycle/unregister-gameplay-event-listener">LifecycleService.unregisterGameplayEventListener</a></li>
<li><a href="/en/sdk/api/services/lifecycle/unregister-monster-death-listener">LifecycleService.unregisterMonsterDeathListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/lifecycle-events">All types of D2RLPlugin/lifecycle_events.h</a></p>

