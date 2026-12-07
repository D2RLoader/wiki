---
title: WriteConsoleMessage
description: >-
  Writes text to the D2RLoader console. The message kind selects the label and
  the color of the text.
published: true
date: '2026-12-07T01:38:17.523Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:09.356Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> WriteConsoleMessage( <span class="d2rl-type">const char*</span> text, <span class="d2rl-type">MessageKind</span> messageKind )</div>

<div class="d2rl-tags"><span>Ordinal 6</span><span>UI thread</span><span>API v0.2.0</span><span>D2RLPlugin/core_exports.h</span></div>

<p>Each line break starts a new console line. D2RLoader writes nothing if the console does not exist yet. D2RLoader does not check the calling thread. The console belongs to the UI thread.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><span class="d2rl-type">const char*</span> text<br>A null-terminated text. If text is null or empty, D2RLoader writes nothing.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">MessageKind</span> messageKind<br>The kind of the message, for example Output or Error.</div></div>
</div>

<p class="d2rl-up"><a href="/en/sdk/api/core-exports">The list of D2RCore exports</a></p>

