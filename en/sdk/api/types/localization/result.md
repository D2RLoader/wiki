---
title: Localization::Result
description: Reports the result of looking up and copying localized text.
published: true
date: '2026-12-06T23:09:00.312Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:00.312Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/localization.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>D2RLoader copied the UTF-8 text and its trailing null byte to the output buffer.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>A required argument is missing, or the key or numeric ID is outside the accepted range.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>2</td><td>D2RLoader could not prepare the namespace, or the text is at least 1 MiB before its trailing null byte.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>3</td><td>The lookup found no active text for the requested key or ID.</td></tr>
<tr><td><span class="d2rl-type">BufferTooSmall</span></td><td>4</td><td>The text exists, but the output buffer is missing or too small. D2RLoader does not copy partial text.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>5</td><td>D2RLoader could not obtain access for the plugin.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>6</td><td>D2RLoader caught a fault during lookup or copying, for example from an invalid pointer.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/localization/get-string-by-id">LocalizationService.getStringById</a></li>
<li><a href="/en/sdk/api/services/localization/get-string-by-key">LocalizationService.getStringByKey</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/localization">All types of D2RLPlugin/localization.h</a></p>

