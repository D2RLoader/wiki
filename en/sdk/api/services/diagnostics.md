---
title: DiagnosticsService
description: The 3 functions of DiagnosticsService, declared in D2RLPlugin/diagnostics.h.
published: true
date: '2026-12-06T23:08:01.872Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:01.872Z'
---

<table class="d2rl-functions"><thead><tr><th>Function</th><th>What it does</th><th>Since</th></tr></thead><tbody>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/diagnostics/enumerate-modification-ranges">enumerateModificationRanges</a></td><td>Lists the exact byte ranges that differ from the expected bytes at a game RVA.</td><td>0.3.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/diagnostics/enumerate-tracked-modifications">enumerateTrackedModifications</a> <span class="d2rl-new">NEW</span></td><td>Lists all plugin patches and inline hooks that D2RLoader currently tracks.</td><td>0.5.0</td></tr>
<tr><td><span class="d2rl-mark d2rl-shared" title="Shared"></span><a href="/en/sdk/api/services/diagnostics/query-hook-status">queryHookStatus</a></td><td>Compares live bytes at a game RVA with the expected bytes and reports the status of the whole range.</td><td>0.2.0</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/types/diagnostics">The types of D2RLPlugin/diagnostics.h</a></p>

