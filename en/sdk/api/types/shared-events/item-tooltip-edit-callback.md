---
title: SharedEvents::ItemTooltipEditCallback
description: >-
  Edits existing tooltip text for the displayed item or its equipped comparison.
  It does not run for an SDK preview.
published: true
date: '2026-12-06T23:09:16.669Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:16.669Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> SharedEvents::ItemTooltipEditCallback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/shared-events/item-tooltip-edit-event">ItemTooltipEditEvent*</a> event, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Called on the UI thread</span><span>D2RLoader</span><span>Since SDK 0.5.0</span><span>D2RLPlugin/shared_events.h</span></div>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the listener.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/shared-events/item-tooltip-edit-event">ItemTooltipEditEvent*</a> event<br>The tooltip text and writable replacement buffer. The event and its buffers are valid only during the callback.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer from ItemTooltipEditListener, which can be null.</div></div>
</div>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/shared-events/item-tooltip-edit-listener">SharedEvents::ItemTooltipEditListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/shared-events">All types of D2RLPlugin/shared_events.h</a></p>

