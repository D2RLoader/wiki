---
title: Input::ActionRegistration
description: Describes a keyboard action that the plugin registers while it loads.
published: true
date: '2026-12-06T23:08:44.925Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:44.925Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/input.h</span></div>

<p>D2RLoader copies the text and callback fields before registration returns. New action presses use the normal in-game keyboard context. A focused input box in a TextEntry plugin panel suppresses new presses, but an already pressed action can still receive its release. D2RLoader uses saved player bindings in place of the supplied defaults.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">structSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The size of this structure in bytes. Set it to ActionRegistrationSize.</td></tr>
<tr><td><span class="d2rl-name">flags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Action registration flags. Set this field to zero.</td></tr>
<tr><td><span class="d2rl-name">logicalId</span></td><td><span class="d2rl-type">const char*</span></td><td>The nonempty ID of the action, as null-terminated ASCII. Use only lowercase letters, digits, hyphens, underscores, and periods. Keep it unique within the plugin and stable so players keep their saved bindings.</td></tr>
<tr><td><span class="d2rl-name">displayName</span></td><td><span class="d2rl-type">const char*</span></td><td>The action name in the Controls menu, as nonempty, null-terminated UTF-8. The limit is 2,147,483,647 bytes before the null terminator.</td></tr>
<tr><td><span class="d2rl-name">category</span></td><td><span class="d2rl-type">const char*</span></td><td>The Controls menu heading, as null-terminated UTF-8. The limit is 2,147,483,647 bytes before the null terminator. An empty string uses Extensions. This pointer must not be null.</td></tr>
<tr><td><span class="d2rl-name">defaultPrimary</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/input/binding">Binding</a></td><td>The default for the first binding slot. Use Key::None and Modifier::None to leave it unbound by default.</td></tr>
<tr><td><span class="d2rl-name">defaultSecondary</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/input/binding">Binding</a></td><td>The default for the alternate binding slot. Use Key::None and Modifier::None for no alternate key by default.</td></tr>
<tr><td><span class="d2rl-name">callback</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/input/action-callback">ActionCallback</a></td><td>The function that receives action presses and releases. It must not be null.</td></tr>
<tr><td><span class="d2rl-name">userData</span></td><td><span class="d2rl-type">void*</span></td><td>A plugin pointer that D2RLoader passes unchanged to the action callback. It may be null.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/input/register-action">InputService.registerAction</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/input">All types of D2RLPlugin/input.h</a></p>

