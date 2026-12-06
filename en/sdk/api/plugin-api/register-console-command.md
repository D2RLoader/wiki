---
title: PluginApi.registerConsoleCommand
description: >-
  Registers a command for the D2R console. Local commands run in the local
  console, and a TCP/IP client can send a remote-enabled command to its host.
published: true
date: '2026-12-06T22:22:48.917Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T22:22:48.917Z'
---

<div class="d2rl-signature"><span class="d2rl-type">bool</span> registerConsoleCommand( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx, <a class="d2rl-type" href="/en/sdk/api/types/console/console-command-registration">const ConsoleCommandRegistration*</a> command )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span><span>Owning thread</span><span>Any time</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/context.h</span></div>

<p>During loading, call from the plugin's load callback. D2RLoader saves the request and tries to register it after the plugin becomes active. A true result at load time does not confirm that the console accepted it. After loading, register on the UI thread that owns the local console. Do not register while the host game thread dispatches a remote console command. D2RLoader does not check the calling thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> ctx<br>The plugin context. It must not be null. D2RLoader must know this plugin.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/console/console-command-registration">const ConsoleCommandRegistration*</a> command<br>The registration. It must not be null. Set registrationSize to at least ConsoleCommandRegistrationRequiredSize. Use a non-null callback and a null-terminated name of 1 to 64 bytes with no ASCII whitespace. Separate aliases with commas or ASCII whitespace. Names and aliases ignore ASCII case. Description, usage, aliases, and userData may be null. The console reads up to 512 bytes of description, 256 bytes of usage, and 512 bytes of aliases. D2RLoader copies the text and keeps the callback and userData pointers. Keep them valid while the command can run.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">bool</span> <br>True if D2RLoader saves the request during load or registers it after load. False if the registration is null or too small, the name is null or empty, the callback is null, D2RLoader cannot find the plugin or save the request, the console rejects a name or alias that is invalid or conflicts with a command or variable, or the console cannot register the command because of an exception.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/plugin-api">All functions of PluginApi</a></p>

