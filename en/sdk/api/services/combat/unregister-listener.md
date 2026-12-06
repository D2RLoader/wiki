---
title: CombatService.unregisterListener
description: Removes a combat listener that belongs to the calling plugin.
published: true
date: '2026-12-06T22:23:28.786Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:23:28.786Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/combat/result">Result</a> unregisterListener( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/combat">ListenerHandle</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/combat.h</span></div>

<p>A listener can remove itself from its callback. Other removals wait for running calls to that listener to finish. Cleanup also accepts a plugin that is faulted or closing.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/combat">ListenerHandle</a> handle<br>The handle from a successful combat listener registration.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/combat/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader removed the listener.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>No current registration has this handle.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The listener belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null or handle is InvalidHandle.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The context is unknown or D2RLoader could not access the plugin for cleanup.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader caught an exception during removal.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/combat">All functions of CombatService</a></p>

