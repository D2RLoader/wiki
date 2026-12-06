---
title: SharedEvents::CharacterHardcoreMode
description: >-
  Reports the mode selected on the character creation panel for a
  CharacterCreate:Create UI message.
published: true
date: '2026-12-06T23:09:15.785Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:15.785Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/shared_events.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Unknown</span></td><td>0</td><td>The message is not CharacterCreate:Create, or D2RLoader could not read the selected mode.</td></tr>
<tr><td><span class="d2rl-type">Softcore</span></td><td>1</td><td>The panel's Hardcore checkbox is off.</td></tr>
<tr><td><span class="d2rl-type">Hardcore</span></td><td>2</td><td>The panel's Hardcore checkbox is on.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/shared-events/ui-message-event">SharedEvents::UiMessageEvent</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/shared-events">All types of D2RLPlugin/shared_events.h</a></p>

