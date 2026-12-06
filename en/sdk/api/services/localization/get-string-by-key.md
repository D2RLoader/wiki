---
title: LocalizationService.getStringByKey
description: Copies the active UTF-8 text for a localization key.
published: true
date: '2026-12-06T23:08:11.945Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:11.945Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/localization/result">Result</a> getStringByKey( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">const char*</span> key, <span class="d2rl-type">char*</span> output, <span class="d2rl-type">uint32_t</span> outputSize, <span class="d2rl-type">uint32_t*</span> requiredSize )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/localization.h</span></div>

<p>An unqualified key such as Title uses the namespace named by PluginInfo.id. Use d2r:strCancel for game text or d2rloader:D2RLoaderSettingsGeneral for loader text. When forceConsole is set and the controller platform has a suffix, the lookup tries that variant first. It uses the original key if there is no entry for the variant. Pass a null or small output buffer and a non-null requiredSize to get the required byte count.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">const char*</span> key<br>A null-terminated key of 1 to 1,023 bytes, excluding the trailing null byte.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">char*</span> output<br>The buffer for the UTF-8 text. It can be null to query the required size.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">uint32_t</span> outputSize<br>The capacity of output in bytes.</div></div>
<div><span class="d2rl-n">5</span><div><span class="d2rl-type">uint32_t*</span> requiredSize<br>Receives the required byte count, including the trailing null byte. It can be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/localization/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>output has the text and its trailing null byte.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>The lookup did not produce text for this key, for example if no table is loaded.</td></tr>
<tr><td><span class="d2rl-type">BufferTooSmall</span></td><td>The text exists, but output is null or too small. The call does not copy partial text.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or key is null, or key is empty or longer than 1,023 bytes.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>The text is at least 1 MiB before its null byte, or D2RLoader could not prepare the namespace.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not obtain access for the plugin.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault during the call, for example from an invalid key or output pointer.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/localization">All functions of LocalizationService</a></p>

