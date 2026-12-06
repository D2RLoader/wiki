---
title: SharedEvents::UiMessageCallback
description: Observes a UI message before normal handling and can stop its delivery.
published: true
date: '2026-12-06T23:09:18.261Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:18.261Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/shared-events/ui-message-action">UiMessageAction</a> SharedEvents::UiMessageCallback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/shared-events/ui-message-event">const UiMessageEvent*</a> event, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Called on the UI thread</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/shared_events.h</span></div>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the listener.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/shared-events/ui-message-event">const UiMessageEvent*</a> event<br>The UI message. The event and its borrowed strings are valid only during the callback.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer from UiMessageListener, which can be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/shared-events/ui-message-action">UiMessageAction</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Continue</span></td><td>Let the remaining listeners run, then allow normal handling if none consumes the message.</td></tr>
<tr><td><span class="d2rl-type">Consume</span></td><td>Skip all remaining listeners, including those with equal priority, and prevent normal handling.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/shared-events/ui-message-listener">SharedEvents::UiMessageListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/shared-events">All types of D2RLPlugin/shared_events.h</a></p>

