---
title: Overlay::CallbackRegistration
description: >-
  Describes a frame callback. The plugin fills this structure and registers it
  during plugin load.
published: true
date: '2026-12-06T23:09:07.502Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:07.502Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/overlay.h</span></div>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of the registration in bytes. Set this to CallbackRegistrationSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Registration flags. Set this to zero in version 1.</td></tr>
<tr><td><span class="d2rl-name">phase</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/overlay/phase">Phase</a></td><td>The phase for the callback. Set this to AfterGameUi in version 1.</td></tr>
<tr><td><span class="d2rl-name">priority</span></td><td><span class="d2rl-type">int32_t</span></td><td>Higher priorities run first. Callbacks with the same priority run in registration order.</td></tr>
<tr><td><span class="d2rl-name">callback</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/overlay/frame-callback">FrameCallback</a></td><td>The function to call during the overlay pass. It cannot be null.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>Optional plugin pointer. D2RLoader passes it unchanged to the callback and does not read through it.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/overlay/register-frame-callback">OverlayService.registerFrameCallback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/overlay">All types of D2RLPlugin/overlay.h</a></p>

