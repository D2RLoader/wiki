---
title: Network::ServerCommandFlags
description: Describes what happened to a server command on the receiving client.
published: true
date: '2026-12-06T23:09:06.128Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:06.128Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/network.h</span></div>

<p>Each current event has exactly one of Handled, Dropped, or Ignored. Test a flag with HasServerCommandFlag rather than comparing the whole value, because a later version can add flags.</p>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">None</span></td><td>0</td><td>No outcome flags are set.</td></tr>
<tr><td><span class="d2rl-type">Handled</span></td><td>1</td><td>The handler or wrapper chain completed without marking the command as dropped. The base handler may not have run. For deferred unit updates such as 0x0C to 0x10, the handler is empty. The event reports that the client queued the update for later. It does not wait for the client to apply the update.</td></tr>
<tr><td><span class="d2rl-type">Dropped</span></td><td>2</td><td>A D2RLoader handler refused the command, for example a path correction (0x2B) with more than 50 points. A wrapper that returns Rejected without calling callNext also sets this flag. In that case the owner is Plugin. A drop does not undo work the dispatcher already did, such as queuing a deferred unit update.</td></tr>
<tr><td><span class="d2rl-type">Ignored</span></td><td>4</td><td>The client did not run a handler, for example because the command size did not fit the opcode or no handler existed. All current game opcodes have a handler in the game table. It also ignores a unit update that fails validation. Examples include a unit type of 6 or more and a command too short for the unit lookup. The client does not queue an invalid update.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/server-command-event">Network::ServerCommandEvent</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

