---
title: LocalizationService
description: The 2 functions of LocalizationService, declared in D2RLPlugin/localization.h.
published: true
date: '2026-12-07T01:37:19.860Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:11.660Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/localization">Types of localization.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/localization/result">Result</a> LocalizationService.<a href="/en/sdk/api/services/localization/get-string-by-id">getStringById</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">uint32_t</span> stringId, <span class="d2rl-type">char*</span> output, <span class="d2rl-type">uint32_t</span> outputSize, <span class="d2rl-type">uint32_t*</span> requiredSize ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Copies the active UTF-8 text for an original game string ID.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/localization/result">Result</a> LocalizationService.<a href="/en/sdk/api/services/localization/get-string-by-key">getStringByKey</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">const char*</span> key, <span class="d2rl-type">char*</span> output, <span class="d2rl-type">uint32_t</span> outputSize, <span class="d2rl-type">uint32_t*</span> requiredSize ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Copies the active UTF-8 text for a localization key.</p>
</div>

