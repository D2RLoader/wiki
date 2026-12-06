---
title: Network::OutgoingClientCommandOutcome
description: >-
  Selects the result of an outgoing client command wrapper layer. The sender
  returns no result of its own. D2RLoader gives the preceding layer a number
  from callNext so that it can tell what happened.
published: true
date: '2026-12-06T23:09:04.902Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:04.902Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.5.0</span><span>D2RLPlugin/network.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Done</span></td><td>1</td><td>The layer reports 0. If it did not call callNext, the command is not sent.</td></tr>
<tr><td><span class="d2rl-type">Rejected</span></td><td>2</td><td>The layer reports 1. Without callNext, the command is not sent. The game can still wait for a reply from the host.</td></tr>
<tr><td><span class="d2rl-type">PassThrough</span></td><td>3</td><td>The layer reports the callNext result, or 0 like Done if it did not call callNext. D2RLoader treats an unknown outgoing wrapper outcome as PassThrough.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/outgoing-client-command-wrapper">Network::OutgoingClientCommandWrapper</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

