---
title: InventoryService.unregisterPlayerPage
description: >-
  Removes a page registration and releases its slot. The plugin can call this
  during unload.
published: true
date: '2026-12-06T23:08:07.817Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:07.817Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> unregisterPlayerPage( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/inventory">PageRegistrationHandle</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/inventory.h</span></div>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory">PageRegistrationHandle</a> handle<br>The page registration to remove.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/inventory/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The registration and its slot have been released.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The page is still in use, for example by a save restore or item move.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The registration or its page slot no longer exists.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The registration belongs to a different plugin or load generation.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>handle is InvalidHandle.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The loader could not acquire cleanup access to the plugin.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>An internal exception prevented the release.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>The loader caught a structured exception during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/inventory">All functions of InventoryService</a></p>

