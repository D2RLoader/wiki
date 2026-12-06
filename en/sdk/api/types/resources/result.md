---
title: Resources::Result
description: >-
  Reports the outcome of a ResourceService call. D2RLoader returns one of these
  values.
published: true
date: '2026-12-06T23:09:14.311Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:14.311Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/resources.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>D2RLoader completed the requested registration, removal, or metadata query.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>A required argument is missing or an input fails validation.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>2</td><td>The registration requests nonzero flags, which this version does not support.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>3</td><td>An internal error prevented D2RLoader from completing the operation.</td></tr>
<tr><td><span class="d2rl-type">Conflict</span></td><td>4</td><td>A conflicting owner or path, or a failed localization refresh, prevented registration.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>5</td><td>No current registration has the specified handle.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>6</td><td>A busy operation result. ResourceService does not currently return it.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>7</td><td>D2RLoader could not obtain access for the calling plugin.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>8</td><td>The registration belongs to a different plugin instance.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>9</td><td>A stale handle result. ResourceService currently returns NotFound when a registration no longer exists.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>10</td><td>D2RLoader could not access supplied memory or caught a structured exception during the call.</td></tr>
<tr><td><span class="d2rl-type">TooLarge</span></td><td>11</td><td>The resource would exceed the limit for one file or the total registered bytes for this plugin instance.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/resource/get-registration-info">ResourceService.getRegistrationInfo</a></li>
<li><a href="/en/sdk/api/services/resource/register-resource">ResourceService.registerResource</a></li>
<li><a href="/en/sdk/api/services/resource/unregister-resource">ResourceService.unregisterResource</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/resources">All types of D2RLPlugin/resources.h</a></p>

