---
title: Network::ClientCommandOutcome
description: >-
  Selects the result of a host-side wrapper layer. The preceding layer receives
  this result from callNext.
published: true
date: '2026-12-06T23:09:03.283Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:03.283Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/network.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Done</span></td><td>1</td><td>The layer returns 0. Use this after callNext to hide the lower result, or without callNext if the plugin handled the command.</td></tr>
<tr><td><span class="d2rl-type">Rejected</span></td><td>2</td><td>The layer returns 1. If it did not call callNext, lower layers did not run and observers get Dropped.</td></tr>
<tr><td><span class="d2rl-type">PassThrough</span></td><td>3</td><td>The layer returns the callNext result unchanged. This preserves special handler results, such as a host retry. Without callNext, D2RLoader treats the outcome as Done and logs it once for that wrapper. D2RLoader treats an unknown outcome as PassThrough.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/client-command-wrapper">Network::ClientCommandWrapper</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

