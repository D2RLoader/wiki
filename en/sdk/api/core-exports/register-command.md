---
title: RegisterCommand
description: >-
  Adds a console command. D2RLoader calls the callback of the command when the
  player types its name in the console.
published: true
date: '2026-12-07T01:38:17.305Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:08.927Z'
---

<div class="d2rl-signature"><span class="d2rl-type">bool</span> RegisterCommand( <span class="d2rl-type">const CommandRegistration*</span> command )</div>

<div class="d2rl-tags"><span>Ordinal 4</span><span>UI thread</span><span>API v0.2.0</span><span>D2RLPlugin/core_exports.h</span></div>

<p>D2RLoader copies the texts of the registration, so they do not have to stay valid after the call. The name and each alias have 1 to 64 characters and no spaces. A comma or a space separates two aliases. D2RLoader changes the name and the aliases to lower case. They must not be the name or the alias of a command that D2RLoader knows, or the name of a CVar. D2RLoader cuts a longer description, usage, aliases, or source text to 512, 256, 512, or 128 bytes. An unknown scope selects LocalOnly, and an unknown access selects Any.</p>

<p>A structSize that ends after userData is enough. The fields after the end of structSize get their defaults: no usage, no aliases, LocalOnly, and Any. Without a source text, the source is the file name of the DLL that holds the callback.</p>

<p>D2RLoader does not check the calling thread, and it does not lock the command list. The console reads the list on the UI thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">const CommandRegistration*</span> command<br>The registration. D2RLoader does not keep the pointer.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">bool</span> <br>true if D2RLoader added the command. false if command or its callback is null, structSize is too small, a name or an alias is not valid or is used already, or D2RLoader could not store the command.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/core-exports">The list of D2RCore exports</a></p>

