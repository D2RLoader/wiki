---
title: Input::KeyListenerCallback
description: Receives a local keyboard event before action dispatch on the listener path.
published: true
date: '2026-12-06T23:08:46.059Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:46.059Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/input/key-event-result">KeyEventResult</a> Input::KeyListenerCallback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/input/key-event">const KeyEvent*</a> event, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Called on the UI thread</span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/input.h</span></div>

<p>D2RLoader calls listeners in registration order. For a tracked key, a blocked press also marks its release as consumed. Blocking a release on the global key-up path does not stop matching action releases. D2RLoader calls the listener during UI input dispatch and does not check the calling thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the listener.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/input/key-event">const KeyEvent*</a> event<br>The keyboard event. It is valid only during this call.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer from KeyListenerRegistration. It may be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/input/key-event-result">KeyEventResult</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Continue</span></td><td>D2RLoader continues to the next listener, if any. This does not clear a prior block for this key.</td></tr>
<tr><td><span class="d2rl-type">Block</span></td><td>D2RLoader skips later listeners and marks the event consumed on this input path.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/input/key-listener-registration">Input::KeyListenerRegistration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/input">All types of D2RLPlugin/input.h</a></p>

