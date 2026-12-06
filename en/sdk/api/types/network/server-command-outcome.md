---
title: Network::ServerCommandOutcome
description: >-
  Selects the result of a server command wrapper layer. The client handler
  returns no result of its own. D2RLoader gives the preceding layer a number
  from callNext so that it can tell what happened.
published: true
date: '2026-12-06T23:09:06.583Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:06.583Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/network.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Done</span></td><td>1</td><td>The layer reports 0. Use it if the plugin handled the command or does not need to report a more specific outcome.</td></tr>
<tr><td><span class="d2rl-type">Rejected</span></td><td>2</td><td>The layer reports 1. Without callNext, lower layers did not run and observers get Dropped. Stopping the client handler can leave the client out of sync with the host.</td></tr>
<tr><td><span class="d2rl-type">PassThrough</span></td><td>3</td><td>The layer reports the callNext result, or 0 like Done if it did not call callNext. D2RLoader treats an unknown server wrapper outcome as PassThrough.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/server-command-wrapper">Network::ServerCommandWrapper</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

