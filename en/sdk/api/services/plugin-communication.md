---
title: PluginCommunicationService
description: >-
  The 6 functions of PluginCommunicationService, declared in
  D2RLPlugin/plugin_communication.h.
published: true
date: '2026-12-06T23:08:19.225Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:19.225Z'
---

<table class="d2rl-functions"><thead><tr><th>Function</th><th>What it does</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/plugin-communication/acquire-service">acquireService</a></td><td>Acquires a function table from another plugin by provider plugin ID and service name.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/plugin-communication/publish-event">publishEvent</a></td><td>Sends an event from the calling plugin to matching subscribers in the same process.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/plugin-communication/publish-service">publishService</a></td><td>Publishes a named function table for other plugins. The calling plugin is the provider.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/plugin-communication/release-service">releaseService</a></td><td>Releases a handle from acquireService. Release the handle only after the last call through the table finishes.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/plugin-communication/subscribe-event">subscribeEvent</a></td><td>Registers a callback for events from a named publisher. The publisher does not have to be loaded yet.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/plugin-communication/unsubscribe-event">unsubscribeEvent</a></td><td>Removes a subscription created by subscribeEvent.</td><td>0.3.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/plugin-communication">The types of D2RLPlugin/plugin_communication.h</a></p>

