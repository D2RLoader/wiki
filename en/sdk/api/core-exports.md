---
title: D2RCore exports
description: >-
  The 14 functions that D2RCore.dll exports by ordinal, declared in
  D2RLPlugin/core_exports.h.
published: true
date: '2026-12-07T01:03:08.018Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:08.018Z'
---

<p>A plugin gets one of these functions from <code>D2RCore.dll</code> by its ordinal, or it links the import library of D2RCore.dll. The SDK header only defines the function. This example gets the first function of the list:</p>

<pre class="codeblock hljs"><code class="language-cpp"><span class="hljs-keyword">const</span> HMODULE core = GetModuleHandleA(<span class="hljs-string">&quot;D2RCore.dll&quot;</span>);
<span class="hljs-keyword">const</span> <span class="hljs-keyword">auto</span> fn = reinterpret_cast&lt;D2RL::CoreExports::VersionFn&gt;(GetProcAddress(core, MAKEINTRESOURCEA(D2RL::CoreExports::VersionInfo.ordinal)));
</code></pre>

<p>D2RLPlugin/core_exports.h has the ordinal of each function in the constant <code>&lt;Name&gt;Info</code> and its function type <code>&lt;Name&gt;Fn</code>. Most plugins do not need these functions: use the services when they give what the plugin needs.</p>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">const char*</span> <a href="/en/sdk/api/core-exports/version">Version</a>(  ) <span class="d2rl-flag">#1</span> <span class="d2rl-flag">v0.2.0</span></div>
<p>Returns the version of D2RLoader as text, for example &quot;1.4.1&quot;.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">bool</span> <a href="/en/sdk/api/core-exports/has-active-mod">HasActiveMod</a>(  ) <span class="d2rl-flag">#2</span> <span class="d2rl-flag">v0.2.0</span></div>
<p>Tells if the game runs with a mod.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">bool</span> <a href="/en/sdk/api/core-exports/is-debug-mode-enabled">IsDebugModeEnabled</a>(  ) <span class="d2rl-flag">#3</span> <span class="d2rl-flag">v0.2.0</span></div>
<p>Tells if the D2RLoader debug mode is on.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">bool</span> <a href="/en/sdk/api/core-exports/register-command">RegisterCommand</a>( <span class="d2rl-type">const CommandRegistration*</span> command ) <span class="d2rl-flag">#4</span> <span class="d2rl-flag">v0.2.0</span></div>
<p>Adds a console command. D2RLoader calls the callback of the command when the player types its name in the console.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">bool</span> <a href="/en/sdk/api/core-exports/register-cvar">RegisterCVar</a>( <span class="d2rl-type">const CVarRegistration*</span> cvar ) <span class="d2rl-flag">#5</span> <span class="d2rl-flag">v0.2.0</span></div>
<p>Adds a console variable (CVar). An earlier CVar with the same name is replaced, unless it is a built-in CVar.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">void</span> <a href="/en/sdk/api/core-exports/write-console-message">WriteConsoleMessage</a>( <span class="d2rl-type">const char*</span> text, <span class="d2rl-type">MessageKind</span> messageKind ) <span class="d2rl-flag">#6</span> <span class="d2rl-flag">v0.2.0</span></div>
<p>Writes text to the D2RLoader console. The message kind selects the label and the color of the text.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">uint32_t</span> <a href="/en/sdk/api/core-exports/get-mod-build-version">GetModBuildVersion</a>(  ) <span class="d2rl-flag">#7</span> <span class="d2rl-flag">v0.2.0</span></div>
<p>Returns the game data build number of the active mod, from the file data/global/dataversionbuild.txt of the mod.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">bool</span> <a href="/en/sdk/api/core-exports/init-mod-integration">InitModIntegration</a>( <span class="d2rl-type">const wchar_t*</span> modName, <span class="d2rl-type">char*</span> errorBuffer, <span class="d2rl-type">size_t</span> errorBufferSize ) <span class="d2rl-flag">#8</span> <span class="d2rl-flag">v0.2.0</span></div>
<p>Adds the d2rloader folder and its files to a mod. The console command &quot;d2rl init&quot; does the same.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">bool</span> <a href="/en/sdk/api/core-exports/update-mod-integration">UpdateModIntegration</a>( <span class="d2rl-type">const wchar_t*</span> modName, <span class="d2rl-type">char*</span> errorBuffer, <span class="d2rl-type">size_t</span> errorBufferSize ) <span class="d2rl-flag">#9</span> <span class="d2rl-flag">v0.2.0</span></div>
<p>Adds the missing D2RLoader files to the d2rloader folder of a mod. The console command &quot;d2rl update&quot; does the same.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">bool</span> <a href="/en/sdk/api/core-exports/compile-mod-bins">CompileModBins</a>( <span class="d2rl-type">const wchar_t*</span> modName, <span class="d2rl-type">BinCompileResult*</span> result, <span class="d2rl-type">char*</span> errorBuffer, <span class="d2rl-type">size_t</span> errorBufferSize ) <span class="d2rl-flag">#11</span> <span class="d2rl-flag">v0.2.0</span></div>
<p>Compiles the Excel TXT tables of a mod to BIN files in its folder-style .mpq. It unloads and loads the game data tables.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">bool</span> <a href="/en/sdk/api/core-exports/pack-mod-mpq">PackModMpq</a>( <span class="d2rl-type">const PackMpqRequest*</span> request, <span class="d2rl-type">PackMpqResult*</span> result ) <span class="d2rl-flag">#12</span> <span class="d2rl-flag">v0.2.0</span></div>
<p>Packs the folder-style .mpq of a mod into one MPQ file with the name &lt;mod &gt;.packed.mpq, next to the .mpq folder.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">bool</span> <a href="/en/sdk/api/core-exports/is-in-game">IsInGame</a>(  ) <span class="d2rl-flag">#13</span> <span class="d2rl-flag">v0.2.0</span></div>
<p>Tells if the local game client is in a game.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">bool</span> <a href="/en/sdk/api/core-exports/execute-console-command">ExecuteConsoleCommand</a>( <span class="d2rl-type">const char*</span> command ) <span class="d2rl-flag">#14</span> <span class="d2rl-flag">v0.2.0</span></div>
<p>Runs one command in the D2RLoader console. Cheats are on while the command runs.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">bool</span> <a href="/en/sdk/api/core-exports/prepare-host-environment">PrepareHostEnvironment</a>( <span class="d2rl-type">char*</span> errorBuffer, <span class="d2rl-type">size_t</span> errorBufferSize ) <span class="d2rl-flag">#15</span> <span class="d2rl-flag">v0.2.0</span></div>
<p>Prepares the environment manifest of a dedicated server that does not use the host UI of D2RLoader.</p>
</div>

