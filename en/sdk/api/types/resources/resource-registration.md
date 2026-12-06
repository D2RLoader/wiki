---
title: Resources::ResourceRegistration
description: >-
  Describes a file to register from memory. The plugin fills this structure
  before calling registerResource.
published: true
date: '2026-12-06T23:09:14.174Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:14.174Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/resources.h</span></div>

<p>D2RLoader copies the path and file contents before registerResource returns. The plugin can then release both buffers.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to ResourceRegistrationSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Registration flags. Set this field to zero in version 1.</td></tr>
<tr><td><span class="d2rl-name">path</span></td><td><span class="d2rl-type">const char*</span></td><td>The full virtual path as a null-terminated string of at most 512 printable ASCII characters. Start with data/. Use the plugin's d2rloader/ &lt;plugin -id&gt;/ namespace or its layout namespace under data/global/ui/layouts/, including controller variants. Use forward slashes as separators. D2RLoader also converts backslashes to forward slashes and converts ASCII letters to lowercase. Do not use empty, dot, or dot-dot segments, or colon, asterisk, question mark, double quote, less than, greater than, or vertical bar characters.</td></tr>
<tr><td><span class="d2rl-name">bytes</span></td><td><span class="d2rl-type">const void*</span></td><td>The file contents. This pointer may be null only if byteCount is zero.</td></tr>
<tr><td><span class="d2rl-name">byteCount</span></td><td><span class="d2rl-type">uint64_t</span></td><td>The number of bytes to copy. One resource can use at most 64 MiB. The current registrations of one plugin instance can use at most 256 MiB in total.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/resource/register-resource">ResourceService.registerResource</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/resources">All types of D2RLPlugin/resources.h</a></p>

