---
title: DiagnosticsService.queryHookStatus
description: >-
  Compares live bytes at a game RVA with the expected bytes and reports the
  status of the whole range.
published: true
date: '2026-12-06T23:08:02.336Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:02.336Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/diagnostics/result">Result</a> queryHookStatus( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/diagnostics/hook-query">const HookQuery*</a> query, <a class="d2rl-type" href="/en/sdk/api/types/diagnostics/hook-status">HookStatus*</a> status )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Any thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/diagnostics.h</span></div>

<p>If the bytes match, the range is Unchanged. If they differ and a plugin patch or hook overlaps any part of the range, the range is Tracked. Otherwise it is Untracked. For a Tracked range, kind is Multiple if both a byte patch and an inline hook overlap it. ownerCount counts distinct plugin owners, and ownerPluginId is set only when there is one owner. Use enumerateModificationRanges for the exact differences.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context. It must not be null.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/diagnostics/hook-query">const HookQuery*</a> query<br>The game RVA and expected bytes. It must not be null. Set structSize to HookQuerySize. Set flags and reserved to zero. expected must point to expectedSize bytes. expectedSize must be 1 to 65,536 bytes.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/diagnostics/hook-status">HookStatus*</a> status<br>Receives the status. It must not be null. Set structSize to HookStatusSize before the call.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/diagnostics/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>status has the comparison result.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not resolve or read the range, prepare the comparison, or collect owners.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context, query, status, or expected is null. A structSize is too small, flags or reserved is not zero, or expectedSize is outside 1 to 65,536 bytes.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not take a lease for a plugin that is loading or active.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault while reading query or expected, reading or writing status, or otherwise processing the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/diagnostics">All functions of DiagnosticsService</a></p>

