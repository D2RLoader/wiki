---
title: Input::ActionCallback
description: Receives an action press or release for a binding on the local client.
published: true
date: '2026-12-06T23:08:44.482Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:44.482Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/input/action-result">ActionResult</a> Input::ActionCallback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/input/action-event">const ActionEvent*</a> event, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>Called on the UI thread</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/input.h</span></div>

<p>D2RLoader calls the callback during UI input dispatch and does not check the calling thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The context of the plugin that registered the action.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/input/action-event">const ActionEvent*</a> event<br>The action event. It is valid only during this call.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer from ActionRegistration. It may be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/input/action-result">ActionResult</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Ignored</span></td><td>For a press, D2RLoader continues dispatch. For a release, D2RLoader ignores the result.</td></tr>
<tr><td><span class="d2rl-type">Handled</span></td><td>For a press, D2RLoader stops dispatch on this input path. For a release, it ignores the result.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/input/action-registration">Input::ActionRegistration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/input">All types of D2RLPlugin/input.h</a></p>

