---
title: SharedEvents::UiMessageAction
description: >-
  Tells D2RLoader whether to continue delivering a UI message after a listener
  returns.
published: true
date: '2026-12-06T23:09:18.128Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:18.128Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/shared_events.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Continue</span></td><td>0</td><td>Let the remaining listeners run and allow normal handling if none consumes the message.</td></tr>
<tr><td><span class="d2rl-type">Consume</span></td><td>1</td><td>Stop all remaining listeners and prevent normal handling of the message.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/shared-events/ui-message-callback">SharedEvents::UiMessageCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/shared-events">All types of D2RLPlugin/shared_events.h</a></p>

