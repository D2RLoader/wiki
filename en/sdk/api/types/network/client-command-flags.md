---
title: Network::ClientCommandFlags
description: Describes what happened to an incoming client command.
published: true
date: '2026-12-06T23:09:02.831Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:02.831Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.4.0</span><span>D2RLPlugin/network.h</span></div>

<p>Each current event has exactly one of Handled, Dropped, or Ignored. Test a flag with HasClientCommandFlag rather than comparing the whole value, because a later version can add flags.</p>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">None</span></td><td>0</td><td>No outcome flags are set.</td></tr>
<tr><td><span class="d2rl-type">Handled</span></td><td>1</td><td>The handler or wrapper chain completed without marking the command as dropped. The base handler may not have run. The result is the handler or chain result. A game rule can still refuse the action. For example, the game can return 1 for a gold drop that exceeds the player's gold, and the event is still Handled.</td></tr>
<tr><td><span class="d2rl-type">Dropped</span></td><td>2</td><td>D2RLoader refused the command on its own checks or found no handler for it. Examples include a wrong command size and opcode 0x62 with a category the game cannot answer. These checks do not apply the command to the game. The result is the value the host returned, usually 0. The flag also applies when a wrapper returned Rejected without calling callNext. In that case the owner is Plugin.</td></tr>
<tr><td><span class="d2rl-type">Ignored</span></td><td>4</td><td>The host did not run the handler because there was no player data or the player's state did not allow the command. For example, the player was dead, dying, or could not be interrupted. The result is 0.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/network/client-command-event">Network::ClientCommandEvent</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/network">All types of D2RLPlugin/network.h</a></p>

