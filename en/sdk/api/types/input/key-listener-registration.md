---
title: Input::KeyListenerRegistration
description: Describes a key listener that the plugin registers while it loads.
published: true
date: '2026-12-06T23:08:46.221Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:46.221Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/input.h</span></div>

<p>On the key-down path, listeners run before plugin actions and D2R key bindings. Return Block to consume the event. On the global key-up path, listeners run before plugin action releases. Bound releases can bypass listeners.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to KeyListenerRegistrationSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Listener registration flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">callback</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/input/key-listener-callback">KeyListenerCallback</a></td><td>The function that receives key events. It must not be null.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>A plugin pointer that D2RLoader passes unchanged to the listener. It may be null.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/input/register-key-listener">InputService.registerKeyListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/input">All types of D2RLPlugin/input.h</a></p>

