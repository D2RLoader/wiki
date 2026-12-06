---
title: PluginCommunicationService.releaseService
description: >-
  Releases a handle from acquireService. Release the handle only after the last
  call through the table finishes.
published: true
date: '2026-12-06T23:08:19.787Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:19.787Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/result">Result</a> releaseService( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/plugin-communication">ServiceHandle</a> handle )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/plugin_communication.h</span></div>

<p>While the handle is held, the consumer must unload before the provider. Releasing it removes that dependency for this acquisition. The call also accepts faulted or closing plugins.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The consumer plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication">ServiceHandle</a> handle<br>A handle that this plugin acquired. It must not be InvalidServiceHandle.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/plugin-communication/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>D2RLoader released the handle.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>D2RLoader has no acquisition with this handle.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The handle belongs to a different plugin instance.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context is null, handle is InvalidServiceHandle, or D2RLoader caught a fault.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get cleanup access to the consumer.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not remove the acquisition.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/plugin-communication">All functions of PluginCommunicationService</a></p>

