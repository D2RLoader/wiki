---
title: Panels::ChildLayoutFlags
description: >-
  Selects the input layouts that can include a child layout. The plugin sets
  these bits in ChildLayoutRegistration. Do not combine KeyboardMouseOnly and
  ControllerOnly.
published: true
date: '2026-12-06T23:09:10.039Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:10.039Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/panels.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">None</span></td><td>0</td><td>Allows the child in both keyboard and mouse layouts and controller layouts.</td></tr>
<tr><td><span class="d2rl-type">KeyboardMouseOnly</span></td><td>1</td><td>Allows the child only in layouts for keyboard and mouse.</td></tr>
<tr><td><span class="d2rl-type">ControllerOnly</span></td><td>2</td><td>Allows the child only in controller layouts.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/types/panels/child-layout-registration">Panels::ChildLayoutRegistration</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/panels">All types of D2RLPlugin/panels.h</a></p>

