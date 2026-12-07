---
title: WidgetService.setText
description: Changes the label of a TextBoxWidget. It does not edit an input field.
published: true
date: '2026-12-07T01:37:32.528Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:26.280Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> setText( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle, <span class="d2rl-type">const char*</span> text )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span>UI thread</span><span>After load</span><span>API v0.4.0</span><span>D2RLPlugin/widgets.h</span></div>

<p class="d2rl-check">An older D2RLoader can give a shorter table without this function. Call it only when <code>HasWidgetServiceField(service, WidgetServiceSetTextFieldEnd)</code> is true.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/widgets">WidgetHandle</a> handle<br>The TextBoxWidget.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">const char*</span> text<br>A null-terminated UTF-8 string of at most 4,095 bytes.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/widgets/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The label has the new text.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The widget is not a TextBoxWidget, or it is an input box.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or text is null, handle is InvalidHandle, or text is longer than 4,095 bytes.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>The handle was released, or its widget does not exist now.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>The handle belongs to a different plugin.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call did not come from the UI thread.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>The plugin is not active. It still loads, or it unloads.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not change the label, or it could not read its handle table.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call, for example from a pointer that is not valid.</td></tr>
</tbody></table>

<h2>Example</h2>

<pre class="codeblock hljs"><code class="language-cpp"><span class="hljs-comment">// From examples/dropdown/dropdown_sample_plugin.cpp.</span>
<span class="hljs-comment">// Widgets is the WidgetService pointer. label is a handle from findWidget.</span>
<span class="hljs-keyword">static</span> <span class="hljs-keyword">auto</span> ShowSelection(<span class="hljs-keyword">const</span> D2RL::PluginContext* context, WidgetHandle label) <span class="hljs-keyword">noexcept</span> -&gt; WidgetResult {
	<span class="hljs-keyword">char</span> text[<span class="hljs-number">32</span>] {};
	std::snprintf(text, <span class="hljs-keyword">sizeof</span>(text), <span class="hljs-string">&quot;Selected index: %u&quot;</span>, SelectedIndex);
	<span class="hljs-keyword">return</span> Widgets-&gt;setText(context, label, text);
}
</code></pre>

<p class="d2rl-up"><a href="/en/sdk/api/services/widget">All functions of WidgetService</a></p>

