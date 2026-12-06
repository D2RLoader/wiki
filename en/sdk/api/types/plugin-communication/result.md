---
title: PluginCommunication::Result
description: Reports the result of a PluginCommunicationService operation.
published: true
date: '2026-12-06T23:09:13.363Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:13.363Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/plugin_communication.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>D2RLoader completed the operation. An event publication can succeed without calling a subscriber.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>An argument did not pass validation, or D2RLoader caught a fault outside a subscriber callback.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>2</td><td>The current service functions do not return this value.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>3</td><td>D2RLoader could not prepare or complete the operation because of an internal error.</td></tr>
<tr><td><span class="d2rl-type">AlreadyPublished</span></td><td>4</td><td>The provider already has a service with this name that is not closing.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>5</td><td>No active publication matches the requested service, or no record matches the supplied handle.</td></tr>
<tr><td><span class="d2rl-type">UnsupportedVersion</span></td><td>6</td><td>The published service version is lower than the requested minimum.</td></tr>
<tr><td><span class="d2rl-type">TableTooSmall</span></td><td>7</td><td>The published table size in bytes is smaller than the requested minimum.</td></tr>
<tr><td><span class="d2rl-type">DependencyCycle</span></td><td>8</td><td>The acquisition would make the consumer depend on itself, or D2RLoader could not complete the cycle check.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>9</td><td>D2RLoader could not obtain access to the plugin in a phase that the operation accepts.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>10</td><td>The handle belongs to a different plugin instance.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>11</td><td>A subscriber callback faulted during event dispatch.</td></tr>
<tr><td><span class="d2rl-type">LimitExceeded</span></td><td>12</td><td>D2RLoader skipped a subscriber because 64 event callbacks were already nested on the publishing thread.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/plugin-communication/acquire-service">PluginCommunicationService.acquireService</a></li>
<li><a href="/en/sdk/api/services/plugin-communication/publish-event">PluginCommunicationService.publishEvent</a></li>
<li><a href="/en/sdk/api/services/plugin-communication/publish-service">PluginCommunicationService.publishService</a></li>
<li><a href="/en/sdk/api/services/plugin-communication/release-service">PluginCommunicationService.releaseService</a></li>
<li><a href="/en/sdk/api/services/plugin-communication/subscribe-event">PluginCommunicationService.subscribeEvent</a></li>
<li><a href="/en/sdk/api/services/plugin-communication/unsubscribe-event">PluginCommunicationService.unsubscribeEvent</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/plugin-communication">All types of D2RLPlugin/plugin_communication.h</a></p>

