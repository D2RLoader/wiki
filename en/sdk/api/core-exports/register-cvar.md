---
title: RegisterCVar
description: >-
  Adds a console variable (CVar). An earlier CVar with the same name is
  replaced, unless it is a built-in CVar.
published: true
date: '2026-12-07T01:38:17.414Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:09.143Z'
---

<div class="d2rl-signature"><span class="d2rl-type">bool</span> RegisterCVar( <span class="d2rl-type">const CVarRegistration*</span> cvar )</div>

<div class="d2rl-tags"><span>Ordinal 5</span><span>UI thread</span><span>API v0.2.0</span><span>D2RLPlugin/core_exports.h</span></div>

<p>D2RLoader copies the texts of the registration. The name has 1 to 64 characters and no spaces. D2RLoader changes it to lower case. It must not be the name or the alias of a command. A built-in CVar of D2RLoader cannot be replaced. The default value must be valid for the type. Bool accepts 0, 1, true, false, on, and off. The CVar starts with the default value.</p>

<p>D2RLoader does not check the calling thread. The console reads its CVars on the UI thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">const CVarRegistration*</span> cvar<br>The registration. structSize must be at least the size of CVarRegistration. D2RLoader does not keep the pointer.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">bool</span> <br>true if D2RLoader added or replaced the CVar. false if cvar is null, structSize is too small, the name is not valid or is the name or alias of a command or a built-in CVar, the type is unknown, the default value is not valid for the type, or D2RLoader could not store the CVar.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/core-exports">The list of D2RCore exports</a></p>

