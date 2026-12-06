---
title: Overlay::FrameCallback
description: Lets a plugin draw an overlay during the local client's render pass.
published: true
date: '2026-12-06T23:09:08.244Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:08.244Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> Overlay::FrameCallback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/overlay/frame">const Frame*</a> frame, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Called on the UI thread</span><span>D2RLoader</span><span>Since SDK 0.3.0</span><span>D2RLPlugin/overlay.h</span></div>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the callback.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/overlay/frame">const Frame*</a> frame<br>The current overlay frame. This pointer is valid only until the callback returns.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer supplied in CallbackRegistration. It can be null.</div></div>
</div>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/overlay/callback-registration">Overlay::CallbackRegistration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/overlay">All types of D2RLPlugin/overlay.h</a></p>

