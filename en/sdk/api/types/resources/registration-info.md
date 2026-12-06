---
title: Resources::RegistrationInfo
description: >-
  Holds read-only metadata for one resource registration. D2RLoader fills it for
  the plugin that owns the handle.
published: true
date: '2026-12-06T23:09:13.890Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:13.890Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/resources.h</span></div>

<p>D2RLoader owns the registration. Changing this copy does not change the registration.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to RegistrationInfoSize before calling getRegistrationInfo. D2RLoader replaces it with the size it supports. It writes no more than the input size.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The reported registration flags. D2RLoader writes zero in version 1.</td></tr>
<tr><td><span class="d2rl-name">handle</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/resources">RegistrationHandle</a></td><td>The handle that D2RLoader assigned when the plugin registered the resource.</td></tr>
<tr><td><span class="d2rl-name">ownerGeneration</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The generation number that D2RLoader assigned to this load of the plugin.</td></tr>
<tr><td><span class="d2rl-name">byteCount</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The number of stored bytes in the registered file.</td></tr>
<tr><td><span class="d2rl-name">state</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/resources/registration-state">RegistrationState</a></td><td>The registration state when D2RLoader read the metadata.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for a later SDK release. Keep it zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/resource/get-registration-info">ResourceService.getRegistrationInfo</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/resources">All types of D2RLPlugin/resources.h</a></p>

