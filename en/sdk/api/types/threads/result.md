---
title: Threads::Result
description: Reports whether D2RLoader queued a callback for a later update.
published: true
date: '2026-12-06T23:09:19.949Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:19.949Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/threads.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>D2RLoader queued the callback. This result does not mean the callback ran.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>The context or callback pointer is null.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>2</td><td>D2RLoader could not queue the callback, or no local authoritative game is available for game work.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>3</td><td>The selected queue already holds 1,024 callbacks.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>4</td><td>D2RLoader could not obtain access for an active plugin.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>5</td><td>D2RLoader caught a structured exception while processing the request, before any callback could run.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/thread/run-on-game-thread">ThreadService.runOnGameThread</a></li>
<li><a href="/en/sdk/api/services/thread/run-on-ui-thread">ThreadService.runOnUiThread</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/threads">All types of D2RLPlugin/threads.h</a></p>

